# The *Commons* / The Common Code

Dynamic Linking Library project. It is directly, and extensively used by the *Client* and *Server* code. It can be found in NeoRTS/NeoRTSCommons.

In spirit, the *Common code* or *Commons* is / are used as a service by the *Server* and *Client*. It has a variety of features ranging from the full *Simulation code* to run an actual gameplay session of our game, to utility code like common string encoding, mostly for sending chat messages over the network. That, amongst much more. When compiling the Commons project, a C# Framework DLL is built and automatically deployed to the relevant dependencies folders on the *Client* and *Server* codebases.