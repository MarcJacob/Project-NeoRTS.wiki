# Server

Secondary console application project, can be found within NeoRTS/NeoRTSServer.

The *Server* is, in and of itself, just a console application able to listen for connection requests on a given port and provide services to Clients that authenticate themselves in order to access various services. It includes the *Commons* but **NOT** the Client code.

Once a connection is established, it expects to receive an Authentication message that, as of now, simply contains the Player's name and serves as a way to confirm that this connection *Channel* does indeed link to a *Player*. A special *Manager* creates a *ConnectedPlayer* object in reaction to that, which is essentially an interface object that allows the rest of the server's services to interact with that player in a simpler, more stable way (for example, although it is not done yet, it would be easy to insulate the server's systems from a sudden disconnect / reconnect event where it wouldn't be worth completely "unloading" the player. Think of "drop time" a lot of online games have).

The *ConnectedPlayer* keeps track of network *Messages* sent through its current *Connection Channel* and is then able to send / receive requests for :
- Matchmaking
- Joining and leaving chat, sending a message
- Anything else we might want to make, as the way it is implemented makes it really easy to iterate with new features.

# The NeoRTS Net Architecture

The *Neo-RTS Framework*'s vision is one of high scales, and that includes the number of potential players interacting as a community for your game. Thus the **net architecture** has to be **highly extendable**. This means that a overpopulation / underpopulation problem should be fixable by simply adding / removing server machines, and that the set of tasks servers have to collectively accomplish must be spread among different *types* of servers in a clever way.

The initial vision for the framework worked as follow:

- Client app: one per player. Allows a player to log onto a *Master Server* and, temporarily, to a *Match Server* in order to play online. With a potential ability for *peer-to-peer* play as well.
- *Master Server*: "Regional" servers which are more like *communication hubs* than actual *servers*. They each possess a (possibly mirrored) database containing player profile information, and their addresses are *ingrained* into the client apps. It is where players meet and start playing matches with one another through *matchmaking* or *custom games*, which triggers them to connect to a designated *Match Server* the *Master Server* knows about through an actively updated list of connected *Match Servers*.
- *Match Server*: Servers doing the bulk of the work required to run *Matches*. Players connected to that server are only connected as long as required for the *Match*. *Match Servers* need to be acknowledged by a *Master Server* by connecting to them.

This is thus a small architecture, but it seemed to me like the simplest possible one where whoever manages the game can easily scale the resources allocated for online play according to population. There might be a need for "helper servers" for the *Master Server*'s work if population gets really high (though I believe you could pretty easily handle thousands of players with a single one if it is well-multithreaded). 

In its current state, the framework does not yet feature a *Master Server* / *Match Server* dichotomy, but a single *Server* app that handles both. Note that because of the *Manager* object design, it would be very easy to split it right now, hence why I did not rush that separation along. An initial separation could be done by running both server types on the same app and have them communicate through a *LocalAppCommunicationChannel* similarly to how the *Client* and *Server* would in the early stages of development.