# Synchronization

How does the framework synchronize data between the Clients and the Server ?

## The Problem with the Classical Solution

The main thing to understand about synchronization in this framework is that going for what I like to call a "Valve solution" was not a possibility here. As a reminder, here's the main idea behind a "Valve Solution”:

- Player joins game, receives data from the server about the data they need to load (Map, objects, sounds...)
- Once the Client has loaded everything it needed, it has been "primed" and is ready to join the State Updated group of players connected to the server. That group of players received a full update of the Game State many times per second (usually featuring the position, rotation, health... of every active object on the server).
- The Server simulates everything and sends the result to every Client. Clients therefore only must show the data as best they can, and maybe run some inter/extrapolation to smooth the experience out.

This approach has pros and cons:

Pros:
- More instinctive to implement with an Object-Oriented approach: you have a bunch of objects running some code, and every frame you take their current state and send it to everyone else (if you're the server). Easy!
- Desynchronization is less of an issue the more "complete" each game state update is. You can potentially update *everything* on every tick and be entirely shielded from desynch problems so long as connection persists.
- Since the Client's state only / mostly relies on the Server's latest update, it means joining an ongoing game is very easy to accomplish: just load the (usually static) data the match "started with" (map, game mode... whatever the server doesn't keep "reminding" the clients about) and then hook the newly connected player to the State Update system.

Cons:
- Very dependent on a strong connection, especially for fast paced games. Since games of that nature are not usually very deterministic (the amount of different things that CAN happen with 60 players each controlling a character with a gun is... pretty high) the client is totally reliant on the server updating it about what's happening EXTREMELY frequently, and any lag will likely mean a worse playing experience.
- **Limited on how complex or big the game can get (and that is the main issue here). Because the server needs to keep sending updates about most if not every object in the game, the amount of data can't get too high otherwise bandwidth gets overloaded.**


Because of this last drawback, the Valve approach is not feasible. Imagine a match involving just 4 players each making an army of 200 units. That is a LOT of positions, healths, mana bars, attack states... to update the clients with. The strategy I ended up using for this project is called *Lockstep*.

## The Lockstep Design

The idea of *LockStep* is relatively simple: assuming the game simulation is FULLY deterministic outside Player input, you end up with the following property.

Take G(T) as the function determining the Game's state at time T. Take G[X](T) as the game's state at time T for client X, or the server for G[S](T).
For clients 1, 2, and server S:

Assuming no player input happens between times T1 and T2, and assuming G\[1\]\(T1\) == G\[2\]\(T1\) == G\[S\]\(T1\), then G\[1\]\(T2\) == G\[2\]\(T2\) == G\[S\]\(T2\).

If any player input happens at time TI (with T1 < TI < T2), assuming it gets considered at time TI exactly on every client and server, then the relationship holds true.

This has the implication that, so long as the starting data is the same, then the entire game can be synchronized just by synchronizing player input actions (that by nature cannot be predicted). This means very little data is needed to synchronize even big simulations with a lot of moving parts: let every client & the server do the work instead of overloading the network bandwidth is the idea.

The pros & cons are basically the contrary of the Valve approach. On top of that there are three challenges to take on due to the complex nature of this design:

- The game simulation must be perfectly deterministic outside player input. This means random number generation is much more difficult to accomplish (as the same number would have to be generated on all ends and be generated again if we ever need to go back in time for a replay or "catch up" system). In some cases, problems as small as float imprecisions can create desynch.
- Any non-deterministic events (player input & cheat codes) must be recorded and synched in a way that makes it be taken into account at the exact same theoretical time on every machine running the simulation.
- If any desynchronization does occur... safe to say trying to restore that game to a working state will be a headache.

In our case making the game simulation fully deterministic on all ends wasn't a great challenge : we're building an RTS so as long as we avoid using randomness in, say, unit AI or combat, we're fine. On both clients and servers, the exact same Match code is running, with the exact same memory management and the exact same Workers. That does not guarantee synchronicity over time of course, since we are lacking an enforced tick rate - meaning slower machines do tend to stray away from what higher end machines simulate over time. But it is a start.

The main challenge was finding a way of easily synchronizing changes in data related to player input. What happens when a player orders some of their units to attack? This is where *DataChangeEvents* come in.

## Data Change Events

A *DataChangeEvent* is the expression of a change in data that "wants" to happen. It features the type of data it wants to change (through the same *Type ID* as in the *Object Memory* part), the affected *Object IDs* and the new value for that data type. Later it could also contain a timestamp of when the event was generated on the player's end as opposed to received by the server.

The idea is that the purely Client-Side code generates these events through any means - UI, key binds, selection system... and sends them to the *Server Match*... and here is where it might get confusing:

- When playing multiplayer, as we'd expect, although we are running our own *Match* object locally, the event gets sent through channel 1 to the *Server*, who receives it, potentially runs sanity checks (to make sure we're not trying to control units we don't own for example), and at the same time "broadcasts" the event back to every client (*including* the one who generated it) so they may also apply it on their ends.

- When playing singleplayer... the event gets sent to the Client itself. Yes, it sends something to itself. The idea is that the Client "gameplay" code such as the *Unit Selection & Control system* shouldn't have to worry about whether the events it generates should be sent to a server or be processed by the *Local Match* directly. When it is the latter, then we "trick" our Client into believing it just received an event to process from the "server" by sending it through channel 0, the "Self" *Communication Channel*.

This explains why there is a "Self" *Channel*. The third *Channel*, "Local Match Channel", exists because sometimes the *Match* object itself generates event messages. To avoid feedback loops of sending -> receiving -> sending as a reaction -> receiving again *ad infinitum* the *Local Match* always sends events generated by itself through a specific channel, whose *received* content it ignores entirely.

And that's for now all there is to say about synchronization in this framework. It is very crude as yet, but it already works well enough for primitive testing and has the advantage of being *extremely* flexible: the *ObjectDataChangeEvent* system can work with **any** type of *Object Data*.

### Synchronization Example : Unit selection & ordering 

The main gameplay element of RTS games is usually selecting your units and right clicking the place you want them to move to.

It is implemented through the *RTSModeUnitControlManager* and the *SelectedPawnsContainer* and *UnitSelector* helper classes. Simply put, the manager makes use of the helper classes to determine at any one time which *Pawns* are currently selected by the Player. 

With that information, the manager is then able to generate a *DataChangeEvent* whenever the player right clicks, "asking" to change every selected *Object*'s AI data to the "Move To" order type, and the clicked position as data. That event is then sent as a Message to whatever is currently running a *Authoritative Match* (Multiplayer = the *Server* is authoritative and every event requires its say so before being applied on any machine, Singleplayer = the *Client's Local match* is authoritative and receives the event through the *Self* channel) so that the event might be taken into account, and in the case of multiplayer, broadcast.