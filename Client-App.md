### Client

The actual Unity project under the main NeoRTS folder. The code can be found under NeoRTS/Assets/Sources.

The *Client* is what the actual player needs to play the game both online and in singleplayer. It includes the *Commons* but **NOT** the Server code. It features mostly code to graphically "represent" a game's state (through the *Pawn* system), UI code (through the *UI Module* system), a global State Machine to drive the user experience (mostly used for major menu navigation), connectivity to a Server, the ability of starting a locally ran, singleplayer game independent of any connection to a server, and finally on the Editor side some tool code to create & edit the *Game Data*. 

The *Client* is the only one of the three Project that directly relies on and runs as a Unity application.