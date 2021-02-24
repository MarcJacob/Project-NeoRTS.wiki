# Pawn System

One of the *Manager*s belonging to the *PlayingState* is the *PawnManager*.

Its role is to manage the entirety of the *Pawn* system. A bit of context: on the client-side, we have a *Match* system whose code and functionality is entirely located with the *Commons*, meaning it cannot contain any code meant for clients to understand what's happening currently, but only the underlying data management.

A specific system on the *Client* was needed to be able to "Watch" the local *Match* object and *represent* the current game state to the best of its abilities, mostly the current state of *Objects*. *Pawns* do just that.

A *Pawn* is strictly speaking the "Unity side", GameObject-based display of *Objects*. Depending on its type, it *watches* specific data related to an *Object* it is responsible for *tracking*. All *Pawns* watch their *Object*'s position and update their linked *Pawn UI Modules*. However, all instantiated *Pawns* have to be from a derived type, with more specific behavior.

All *Pawn Types* exist as a prefab within the project assets which possesses the associated code on its root object, and the default *Actor* for that *Pawn Type*, something I will not get into in great detail (*Actors* are basically wrappers for graphical content that can be assigned to a *Pawn* and receive string-based events from them). The *ObjectPawnManager* automatically loads every *Pawn Type* and *Actor* the first time an *ObjectPawnManager* is instantiated. From there, it will watch the local *Match*'s memory and react to new *Objects* being spawned, determine which *Pawn Type* and *Actor* to use (something it does through the spawned *Object*'s *Object type*) and finally give the newly instantiated *Pawn* a chance to start watching data by passing it the local *Match*'s memory manager through the *LinkToGameData* function.

## Pawn UI Modules

In order to be able to display information about a *Pawn*'s tracked *Object* using UI elements, the *UI Module* system was adapted to be usable on the *Pawn* level. Very simply, *UI Modules* deriving from the type *PawnUIModuleComponent* can be used by *Pawns*. These special *modules* will update their position on screen automatically, staying at a certain (parameterizable) offset from their target *Pawn*. They are parented to a specific object, itself located below the global *UI Root*. They are, finally, automatically discarded when the associated *Pawn* gets destroyed.

## Current Pawn types

Currently, only a single *Pawn Type* exists that significantly expands on the behavior and tracked data of the base class: *Unit Pawns*.

A *Unit Pawn* makes use of a single *Pawn UI Module* a *health bar*. It simply makes sure to update its current value (from 0 to 1) depending on the associated *Object*'s health and maximum health.

It tracks a lot more data than the base *Pawn* type does: the *Object*'s current AI data, health data, movement data and weapon data so that it might play the proper animations when a unit moves, attacks, takes damage, dies... 

Another *Pawn type* exists that does not add any functionality from the base class, used for objects which do not feature any animations, and do not need to display any information beyond simply being at the right position and having the right model.