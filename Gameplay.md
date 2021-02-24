# Gameplay

A game using the NeoRTS framework runs its actual "Simulation" gameplay code using a *Match* object. A Match object, upon being fed *Start data* (which, as of now, contains all starting *Objects*), starts simulating a game using a mix of *Managers*, *Workers* and the *Object Memory*. Currently, a Match only ever ends if one of its players disconnects from the server (the match is thus ended externally). It never ends in Singleplayer as for now the only way of leaving the game at that point is to close it entirely - current code is lacking an endogenous end condition.

All code relevant to / contained within *Match* objects: 

- [Managers](https://github.com/MarcJacob/Project-NeoRTS/wiki/Managers) : The Match Object has its own set of Managers
- [Objects & Memory](https://github.com/MarcJacob/Project-NeoRTS/wiki/Objects-&-Memory) : The Match's current State is the sum of its Objects.
- [Workers](https://github.com/MarcJacob/Project-NeoRTS/wiki/Workers) : The vast majority of Match features are simulated by *Workers*
- [Synchronization](https://github.com/MarcJacob/Project-NeoRTS/wiki/Synchronization)

Link to current Feature Examples:

- [Space Partitioning System for Target Search & Collisions](https://github.com/MarcJacob/Project-NeoRTS/wiki/Feature-Example-:-Space-Partioning-System)
- [Object Spawners](https://github.com/MarcJacob/Project-NeoRTS/wiki/Feature-Example-:-Dynamically-Spawning-Objects)
- [Unit Movement](https://github.com/MarcJacob/Project-NeoRTS/wiki/Feature-Example-:-Unit-Movement)