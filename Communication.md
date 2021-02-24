# Communication

## Channels 

Building an Online game, you are better off developing with the Clients / Server(s) duality in mind from the start. "Converting" code from Singleplayer to Multiplayer, whatever that means, ranges from headache-inducing to straight up impossible. This means the more you wait before putting your (and your teammate(s)'(s)) mind(s) in the paradigm of building a multiplayer game that will at some point have to rely on data synchronization and security, the more work you create for yourself down the road. And that's more of an exponential relationship than a linear one...

As such, my very first priority when starting the project out was to make it exactly so : build the code base around the reality of (potentially) having to communicate with *something* that isn't the app itself (*...at least not always, clarified later*) to run the game. Yet, I didn't want to tangle with *actual* Networking code right away.

Introducing: the **Communication Channel** object / layer of abstraction.

A *Communication Channel* object **class** defines the ability of creating a channel making use of a specific communication protocol, usually provided with the information it needs to find its interlocutor (the rule one channel object = one interlocutor isn't strictly enforced but it is what's expected). An **instance** is thus a "linked up" object that is ready to send and receive message with a specific interlocutor, using a specific protocol. All communications use the *MESSAGE* data structure, which is basically a fancy wrapper around an array of bytes, the first 4 of which being a **header** that defines the Message's type and purpose.

Although currently there is such a *Channel* type that uses a TCP connection and is thus network-capable, it did not come along until relatively late in development. For about a third of the total development time (~130 hours as of writing this), not a single line of networking code existed, and instead the client & server existed both within the same application (back before the code was divided into three different projects). To communicate, they simply used a *LocalAppCommunicationChannel* which had a very simple "protocol" : be linked with another such channel before usage, and then simply call the "paired" channel's Receive() function when sending a *Message* through.

It was crude, but it worked: the transition to networked communications was almost entirely seamless, and a surprisingly small percentage of the code base was really affected.

Nowadays, the *Client* even still uses that simple *Channel* type, and it's paired with... *itself*. And there's two of these channels. The reason for that will be explained in the Gameplay / Simulation section.

## Message Packers

In order to create and decode *MESSAGE* data structures, a whole other layer of abstraction called *Message Packers* is used. *Message Packers* define an encoding & decoding scheme from a data structure of a certain "format" (simplest "format" being *unmanaged* structures that can all just be directly reduced to a single sequence in memory) to a byte array (returned as a *MESSAGE* to include meta data such as the **Header**) and back.

A single *Packer* type defines an entire encoding / decoding *scheme*, so it is not necessarily on a one-to-one relationship with a certain message *Header/Type* or with a certain data structure to be transferred. Some are, others like the *SimpleMessagePacker* are used extensively for a wide variety of purposes as it is able to work with any data structure deemed to be *unmanaged* (IE no direct & indirect underlying pointers or references are needed to implement it).

In usage, the Server and Client both maintain a globally accessible set of channels that are identifiable through a unique ID (which the channel objects themselves are aware of). This is done through a *ChannelContainer* object. In the case of the Server, the number of active channels varies a lot, whereas the Client has a maximum of three (the "Self" channel, the "Server" channel and the "SP Match" channel).