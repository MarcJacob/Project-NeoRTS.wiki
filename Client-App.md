# Client

The actual Unity project under the main NeoRTS folder. The code can be found under NeoRTS/Assets/Sources.

The *Client* is what the actual player needs to play the game both online and in singleplayer. It includes the *Commons* but **NOT** the Server code. It features mostly code to graphically "represent" a game's state (through the *Pawn* system), UI code (through the *UI Module* system), a global State Machine to drive the user experience (mostly used for major menu navigation), connectivity to a Server, the ability of starting a locally ran, singleplayer game independent of any connection to a server, and finally on the Editor side some tool code to create & edit the *Game Data*. 

The *Client* is the only one of the three Project that directly relies on and runs as a Unity application.

## Client States (Game flow)

Very quickly in development, a need arose to split the Client management code (at the time mostly concentrated within *GameClient*) within multiple classes housing code for the set of data and behaviors needed when the *Client* is in a certain... *State*.

A *Client State* does not pay taxes or swear homage but it does simplify the construction of the *Client* app in how and when different sub systems get initialized and (re)activated. They can handle any kind of behavior - *MESSAGE* based behaviors, UI interactions (through *UI Modules*), *Manager* interactions (States possess their own *Managers* on top of the *GameClient* singleton object itself also possessing his own. The difference being *GameClient* Managers are permanent, and *Client State* Managers only persist as long as the State itself does. Both can be accessed through the *GameClient*'s *GetManager* function), and sometimes debugging.

## Client-Side Game Simulation

As we make use of the *Lockstep* system, a full *simulation* of a *Match* is ran on the *Client* no matter if we are playing online or offline. The *LocalMatchManager* is a *Manager* whose role is to wrap the *Client*'s unique *Match* object, initialize it, update it, transmit messages...

That *Manager* exists only during the *PlayingState*. If playing Singleplayer, the state creates the *Match Start Data* and transmits it to the manager to initialize the *Match* with and start playing. If playing Multiplayer, the *Match* and its Manager are primed to receive that data from a *Message* instead, and until that point are put in a waiting state. Once overhauled the *LocalMatchManager* will probably be created and primed for either mode of play by a *LoadingState* with the *PlayingState* only starting once the *Match* has its data and is starting its update cycle.

## Client-Related Pages:

- [Pawn System](https://github.com/MarcJacob/Project-NeoRTS/wiki/Pawn-System) : How the Client displays the current Game State
- [UI Management](https://github.com/MarcJacob/Project-NeoRTS/wiki/UI-Module-System)
- [Game Data & Editor Code](https://github.com/MarcJacob/Project-NeoRTS/wiki/Game-Data-&-Editor-Code) : Although Game Data concerns both the Client and Server, creating and editing that data is done on the Client Unity project through Editor code
- [Common Code (shared with Server)](https://github.com/MarcJacob/Project-NeoRTS/wiki/Common-Code)