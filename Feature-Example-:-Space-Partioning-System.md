# Space Partioning System for Querying Nearby Objects
_**(Particularly useful for Target Search and Collisions)**_

In an RTS, a LOT of what happens is based on how far apart things are from each other : aggro range, cast range, attack range, vision range, collision radius...

From the start I knew I would eventually have to come up with the best system I could design in my junior mind to reduce the massive performance cost of... things interacting with other things depending on distance. If you've been tempted to code AI battles in your Unity scenes before, you might not know that optimizing search by distance is a **big deal**.

The solution(s) is a type of solution called "Spatial partitioning", as in making the relevant data quickly accessible through a world position. This usually involves "physically" (in memory) placing / pointing to your data in a way that mimics the actual placement of your data in the world.

## Simple solution : Object Oriented Cell System

A very simple, yet very effective implementation of this is what I call a "Cell system”: your map gets divided in "Cells" on the X / Z 2D plane, sometimes all of them square (thus forming a grid) or sometimes shaped differently (to follow the map's layout better for example, especially if you want to use the same Cell System for pathfinding). The principle is simple: through some algorithm, you keep track of where things are, and place them in memory that is quick to access from a given cell depending on their position. A "naive" implementation (when performance is not critical) is to assign a container of *Object* / *Entity* / *Whatever really* references to the cell, preferably of a type that has a dynamically resizable *length*. With that done, you've already massively optimized performances of target search algorithm (among many others) because now you can very easily cull distance comparisons against *Objects* that could not possibly be in range to be affected (for example, when looking for the closest enemy, you can stop searching Cells *further away* than a cell where you have found a *potential target*, since they couldn't possibly be closer).

My solution is similar: the same concept of *Cells* is present, except the way they "point" to what's inside of them works differently. See, for the same necessity of *data locality* that I had to deal with when building my *Object Memory* system, I could not go with assigning a dynamically resizable container for each cell, as that would spread the actual data out in memory in an unacceptable way (at least to my "*I need to optimize this even if it was never going to be a problem to begin with*" mind).

### What about keeping data locality through a fixed amount of memory per Cell ?

The first working implementation simply gave each cell a fixed size array of *uint* data, which was meant to contain the IDs of *Objects* located within this cell. This had two problems:
- The maximum amount of *Objects* a *Cell* could hold was **fixed**. This meant that if ever too many *Objects* entered the same *Cell*, the whole simulation would crash. Guess what kept happening when I was playing around triggering big battles on the map?
- It was extremely memory inefficient, to an unacceptable degree, even on *modern hardware*. Imagine a map with 50 x 50 cells... that's 2500. Times 10. 25 000 "spots" to hold *Object IDs* in (taking a total of 100 kB...) when *the maximum number of Objects that could possibly even exist was capped at 1000*.

As such I ended up scrapping the frankly lazy idea of constant memory for each *Cell*.

## Implementing a Property Centric Cell System

I eventually had a spark :

*We can only have a fixed maximum amount of Objects at once over the entire map.* What if a memory pool big enough to hold as many IDs was allocated and then *shared* by the *Cells* ? It would theoretically work since if an *Object* enters a *Cell*, then either it was spawned, meaning we have memory left, or it *left another Cell*, freeing up the memory we need. Moreover, it being a single sequential block of memory means that it will works *wonders* with the CPU cache. Especially when iterating over that memory, looking for a target or affecting things in range of something else.

**Now, of course, actually implementing this would prove very difficult.**

### The New Role of Cells

Here is how it works: picture each *Cell* no longer as its own construct with its own local memory for holding *Object IDs* in, but rather *property owners*. *Cells* can *Own* a part of the *Common memory* or *ID slots memory*. They are essentially fancy pointers that do not actually use pointers (at least not as class fields). They contain three numbers:

- The ID of the first slot they *potentially* own (important detail: *Cells* can end up owning **no memory** / **no slots** at all)
- The amount of *slots* they own, and are taken by an actual *Object* (as opposed to *free slots* which are always of value *uint.MaxValue*)
- The amount of *slots* they own in total. The amount of *Free slots* can thus be calculated easily.

Finally, *Cells* follow one rule in how they are laid out in this common memory. Their *right* and *left* neighbors must correspond to the *next* and *previous* neighboring *Cell* in the grid, IE X+1 and X-1 respectively (except for edge *Cells* that have a neighbor inside another row). Thus a *Cell* will always be "*placed*" in the common memory *right after* its previous neighboring *Cell* and *right before* its next neighboring *Cell*. As an example, picture a 2*2 *Cell* grid with a total of 12 slots to share. If the *Objects* are perfectly spread among the *Cells*, you would get this ('|' represents the separation between two ID slots in memory):

(Cell 0 start) 0 | 1 | 2 | (Cell 1 start) 3 | 4 | 5 | (Cell 2 start) 6 | 7 | 8 | (Cell 3 start) 9 | 10 | 11 

Makes sense, right? Here the actual IDs do not matter, you could place them in any order. All that is important to notice is that the memory is **filled** because none of the IDs in memory are equal to the maximum value a *uint* can hold.

Now, what happens if every object moves to Cell 1? This is how the memory what the memory would look like:

(Cell 0 start) (Cell 1 start) 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | (Cell 2 start) (Cell 3 start)

Remember that each *Cell* keeps track of how many slots it *owns*, so there is no risk of mistakenly thinking *Cell 0* owns anything. You might also notice that it is possible for *Cells* to be placed in the same location, including after the last actual slot.

One last example: half of the *Objects* move to Cell 0 and half of the others move to Cell 3. If you have understood everything so far you should be able to picture the memory distribution. If not, here it is:

(Cell 0 start) 0 | 1 | 2 | 3 | 4 | 5 | (Cell 1 start) (Cell 2 start) (Cell 3 start) 6 | 7 | 8 | 9 | 10 | 11

I hope it is starting to become clear.


### Redistributing Memory Over Time

I will not go into detail as to how the automatic redistribution of memory is implemented. If you want to (try to) find out, you can visit the code. It's all in the CellSystem file IIRC. All there is to understand, in principle, is that the sum of all "movements" in a *Tick* are resolved by a dedicated *Worker* that runs before any other. From these *movements*, the new number of slots each *Cell* **needs** is easy to determine, and if ever a *Cell* ends up not owning enough memory, it is able to "*ask*" for more from its left and right neighbors, which might trigger these neighbors to do the same (hence propagating the request for memory, sometimes actually finding some *hundreds* of cell to the right or left. Thankfully that part is not performance critical, and by nature is difficult to overload for long).

Finally, for checking *whether* Objects have moved from one tile to another, I have not yet felt the need to do anything smarter than using a *Worker* (the same as the one generating the *movements*) to iterate over every single object in possession of a *Cell position data* and a *Transform data* component and checking their current position compared to their current *Cell position*. It could be cleverer in not checking *Objects* that cannot move for example, but unless there are tons of *Objects* that keep moving around I really don't see this *Worker* ever being overloaded, and it'd be **very easy** to parallelize as it runs *first* and has very few dependencies.

Having access to this *Cell System* that automatically takes into account all *Objects* with the right components is a massive advantage in implementing any feature that cares about where things are... which is a LOT of features. With this system I managed to also keep it all "Cache-friendly" AND memory efficient, as now the size of that memory pool depends on how many *Objects* at once we want to be able to support, rather than the number of *Cells* there are.

## Current Usage

With this implemented, it becomes very easy to implement some commonly problematic features. 

### Target Search 

For every *Object* with an AI, an owner (IE a "side"), and a weapon (IE a reason to target things...), AND a Cell Position component, check their Cell's coordinates in the grid, and start a search algorithm that gradually looks inside further and further Cells until potential targets have been found, and only THEN run any actual distance comparisons.

### Collisions

Although the need hasn't arrisen yet, I have already planned how to use Cells to optimize collisions.

Collisions are ran by a single *Worker* on all Objects that possess a *Collision* component which gives the collision radius of that Object, and whether collisions should affect that Object's position (static / dynamic).
Very simply, on every Tick during the *Pre Work* phase, the Worker builds a list of data structures called the *Collision World* for this Tick. If you've read about Workers you might notice the implication here : it is indeed possible to write code that runs over every Object similarly to the *Work* phase in the *Pre Work* phase. This means this step could probably be split into its own Worker.

Each of these structures contain an *Object ID*, a duplicate of whatever is inside their *Collision component* and their *Position* in the world. Then, during the *Work* phase, for every Object that possess a *Collision* component and are not *static*, the entirety of the *Collision World* is inspected for collisions with this Object (apart from itself of course). From every collision, a *Collision Vector* is created. Once the entire Collision World has been inspected, all *Collision Vectors* come together to shape the direction in which the Object will slide.

This could be optimized quite heavily by only checking for collisions between objects that are in neighbouring cells (or more, depending on how large each cell is and how large the collision radi are). Whether it would be worth it has yet to be determined - after all, since every collidable object is a sphere, checking for collisions is nearly costless. 
