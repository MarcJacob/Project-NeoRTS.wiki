# Worker system

## Workers in Abstract

In order to run the simulation, some of the work is done by *Managers* directly, in a way that was never meant to be multithreaded or otherwise broadly optimized. Manager code can technically achieve anything, but it is "trusted" to be relatively lightweight. However, no matter how performant our algorithms are, the sheer amount of work can get phenomenal with a high number of complex Objects. Multithreading was going to become a necessity eventually (although to this day it still was not necessary to add any of it...), and thus the framework needed a design that would make it easy to parallelize as much of the work as possible whenever we got around to doing it.

Introducing: *Workers*. Worker objects represent "units" of work within the *Worker Pipeline* which is the bulk of the work needed to run a single Tick of the simulation. *Workers* are "Singleton" objects at the scale of a *Match* object. 

## The Worker Pipeline

*Workers* are held by the owner Match inside a List, which determines the order in which they run. There are 5 stages in the **Worker Pipeline** :

- Frame Begin: the *Worker* can do work when the Tick / Frame begins. However, it runs before any other stages on any other *Worker* types, meaning work that depends on other *Workers* running first can't be done here. Once all *Workers* have ran their *Frame Begin*, the *Pre-Work*->*Work*->*Post Work* stages start.

- Pre-Work: the *Worker* can do work before it starts iterating over every *Object*, IE this stage only runs once like the previous one. However, at this point every worker has ran their *Frame Begin* stage, and all *Workers* higher in the list have ran their *Pre-Work*, *Work* and *Post Work* stages. This means dependencies on other *Workers* have been "resolved" for this Tick at this point.

- Work: the bulk of the actual work for most *Workers*. Runs once per *Active / Living Object*. On each iteration the *Worker* is given an *Object ID* it can use to query data through a protected access function all *Workers* have called *FetchObjectData(Type, ID)*.  

- Post Work: same as *Pre-Work*, except runs after *Work*. Following this stage, the next *Worker* in the list's *Pre-Work* begins. If this was the last *Worker* in the list, then every *Worker* proceeds to run the next stage.

- Frame End: Every *Worker* has ran the rest of the pipeline at this point. This can be used for "final cleanup" work to prime the Worker for the next Tick, but before it actually begins.

Note that **every** stage of this pipeline run **after** *Managers* get updated.

## Discipline in Accessing Data

The point of this whole system is to be able to add new features in a way that allows extreme granularity in the actual data processing: *Workers* can get quite complex but it is usually not difficult to split them into smaller *Workers*. To help enforce this idea, *Workers* are, in spirit, forbidden from maintaining a direct reference to the *Match* object or to any of its *Managers*. **All data references the *Worker* is going to be reading from or writing into must be cached on construction, which happens at the start of the *Match*. Usually they need to cache a reference to the underlying array of data owned by *Containers* in the *ObjectMemoryManager*.**

## Multithread & Feature control

Although currently a single thread executed the whole pipeline for every *Worker* following the List as declared by hand in code, you can probably see how easy it would be to automatically figure out **dependencies** and organize the *Worker* objects into multiple "layers" of parallel execution. At least, that's how it seems to me in theory. It also allows for neat organization of gameplay features into bite sized code classes that can easily be disabled by simply not creating the Worker during *Match* construction.

Currently *Workers* already do a range of tasks: processing object movement, combat, unit AI, spawning from special buildings, death, target search, unit collision... As an example, it only took me half an hour to implement the latter! Granted, it is a "dumb" implementation, but it could be made to benefit from the same optimization *target search* does, whenever I get around to it.

## Creating a New Worker

*Creating* a new worker type from scratch is actually pretty simple: define a new class within the *Commons* assembly that inherits from *Game_Worker_Base*. Satisfy the few requirements of that base class, and then simply override any of the 5 pipeline functions you want your worker to use. If your *Worker* needs to read from or write into any external data (which it likely does...) then fill whatever references to it in through construction parameters which you can then satisfy within the *Match* construction code. You might take notice of the *IObjectDataContainerHolder* interface, which defines the ability of returning a *DataContainer* of any type. This essentially allows passing in the *ObjectMemoryManager* itself into the *Workers*' constructors without breaking the "no direct reference to the *Match* or its *Managers*" rule which simplifies the constructor prototypes greatly.

Usually, the references you will need cached inside a *Worker* are simple array references into Data owned by *Containers*, but it can really be anything else. One *Worker* even has a reference to a *Function* so that the code for it could be written inside a *Manager* without breaking the rule.