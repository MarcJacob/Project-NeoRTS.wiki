# Objects & Memory : Property Centric design

## Objects in abstract

In a game ran on the NeoRTS framework, all dynamic elements that are part of the game (think Units, Buildings, Projectiles, Persistent spells, Destructibles...) are interchangeably known as *Entities* or, more commonly (and as in code) : *Objects*.

The problem Objects solve is relatively simple: we need our simulation to update more-or-less independent objects of variable types, data, and behaviors. Especially with a heavily object-oriented language like C#, there are many options. Each have their pros and cons. It is tempting to go for a very simple solution where, for example, you would design each of your broad *Object* types by inheriting from an Object class, or by composition through components that would be centralized by an *Object* instance through a list of references.

That solution would work well in many cases, but not here: I had high ambitions for the performances of the game and wanted to support at least 4 figures of dynamic objects being active in a single match at a time. When you want to go that high, you cannot scuff on any major performance concerns, and the one many solutions do sacrifice is **Cache locality**, or **Avoiding Cache Misses**.

## Data Components & Containers

The fact is that we need our data to be tightly packed together in memory so that as much of it as possible can be loaded together into processor caches and thus give a great speed boost to our object processing throughput. This means the data has to be organized in a way that disallows design simplifications and flexibility like the aforementioned object-oriented solutions get.

I thus built a design that prioritizes where the data ends up in memory and speed of reading and processing that data, at the expense of flexibility when necessary. This is known as a *Property Centric* design.

*Objects* can "own" *Data Component*, which are simple, usually very small data structures, often pure data containers with no methods or complex constructor. The actual data is laid out inside DataContainer objects, which are simply a wrapper around an array of a specific type of data structure and are able to react to *DataChangeEvents* (Explained later). All *DataContainers* are centralized within the *ObjectMemoryManager*, one instance of which every *Match* object owns.

In order to assign that data to actual *Objects* and generally manage it, *Object* instances turned out to be simple lookup tables. Each *Object* contains two arrays of constant size of type *uint*. The first contains the *Type ID* (*which is also the ID of the actual container*) of an owned component (*which gets calculated through reflection in alphabetical order, so as to maintain consistency across machines given they have the same version of the codebase*), and the second contains the corresponding index within the *DataContainer* of the actual type...

Finally, the *Objects* themselves are also contained within a single block of memory within the *ObjectMemoryManager* as well. Since all are allocated at the start of the Match, and because the max amount of Objects being active at the same time is a known constant, this means we can easily iterate over the *Objects* and their *Owned Data* given that we have access to the *Objects* array and whichever *Container* we want to read from or write into. This is what *Workers* do.

## Creating new Object Data

Creating a new type of data is extremely easy : access the *Commons* assembly code and copy one of the existing data structures like OBJECT_DATA_HEALTH in order to keep the class attributes (the *ObjectDataTypeID* one is necessary to identify the structure as an *Object Component*). Rename your structure (following the naming pattern of OBJECT_DATA_[WHATEVER ELSE] is recommended but not strictly needed) and give it whatever data you see fit, as long as the structure remains **Unmanaged** (IE no directly or indirectly containing a reference type). Once done it will be automatically detected and used by the *ObjectMemoryManager*, will have a *Type ID* and will thus be assignable to *Objects*. 

