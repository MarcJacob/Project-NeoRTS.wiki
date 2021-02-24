# Welcome to the NeoRTS wiki!

## In this Wiki you can explore the abstract thought and current implementation strategy behind every broad feature of the framework.

### Link to current Client build : https://drive.google.com/file/d/14_UJcRmgkqBtBGLjMqTX6O8486oE9Dlb/view?usp=sharing

Note that the game isn't in a playable state : all present interactive elements are built as a test, using the Framework beneath as a service of sorts. 
Development was entirely streamed on my Twitch channel : https://www.twitch.tv/Hoshiqua
... and entirely uploaded to my Youtube channel : https://www.youtube.com/channel/UCvdyDp5GVFhEls_3hy7M38A

Because of my break in streaming, and because I'd probably start again from scratch anyway, development of this framework is suspended.

## Intro

The Neo RTS framework is my attempt at building my very own Online RTS game in the cleanest way I could achieve, without using any third party libraries other than Unity itself, and only for the Client (no Unity code is strictly speaking used outside the Client code base, although they might still have a reference to it that I forgot to remove).

The only language used across the entirety of the code (to my regret, see the last section) is C#, including so-called "unsafe" code. All network communications go through my custom made network solution that relies only on the C# socket API, for now using only TCP.

The code is split into three different projects : the *Client*, the *Server* and the *Commons*.

## First Time ?

The best way to read this wiki is probably the following:

- Read about the [Client App page](https://github.com/MarcJacob/Project-NeoRTS/wiki/Client-App) without going deeper
- Same with the [Server App page](https://github.com/MarcJacob/Project-NeoRTS/wiki/Server-App-&-Net-Architecture), with the Architecture part being a possible skip
- Read in-depth about the [Common Code](https://github.com/MarcJacob/Project-NeoRTS/wiki/Common-Code)
- Come back to reading purely Client related & Server related code now that you have the full context of its place

Untested as yet, but this was how the code base was presented on the [ReadMe page](https://github.com/MarcJacob/Project-NeoRTS) before its contents were moved to this Wiki.