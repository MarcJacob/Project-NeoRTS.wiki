# Editor code & Game Data

In multiple places in this document, you've seen mention of the *Game Data* layer which mostly exists within the *Commons*, as it is used mostly by the *Match* code. Nevertheless, I decided to not speak about it in detail until reaching this part, to put it in context with the Editor code used to create and manipulate this data, as well as export it to a format both the *Server* and *Client* apps can read.

*Game Data*, rather confusingly I admit, only designates data that *links* together the different resources (data components, pawn types, actors...) the game is shipped with. This is what allows us to bring order to our codebase and resources to make it into an actual RTS game with *Units*, *Buildings*, *Destructibles*, *Abilities*...

It is generated with the help of *Scriptable Object* types in the *Client*'s project assets (under "Assets/Bulk/Game Data Building/") with specific editor code, and other assets like the *Pawn Type* and *Actor* prefabs.

Currently, *Game Data* contains the following:

- Object *Archetypes* that define a set of *Data Components* and *default values* for them
- Object *Types* that define an *Archetype*, possible overrides to the *Archetype*'s component types and / or default values, a name, an *Actor* and a *Pawn Type*. The last two being defined through an ID that is meaningless on the Server side but allows *Clients* to construct the correct *Pawn* for a given *Object Type ID*.

On the editor side, things are linked through references to one another and simple serialized data. Once the data gets exported from the *Game Data Window* (which you can find by opening the *Client* Unity project and going to the *Tools/Game Data/* menu), everything gets resolved to an ID based system and encoded in a custom-made binary format called "gameDat". The exact way the format works can be found in the *Commons*, under the "Resources" folder.

Given the files were exported and distributed appropriately, the *Client* and *Server* applications will detect and load them on startup, and you will then be able to spawn *Objects* using an *Object Type ID* rather than a full definition of the Object's *Data Components*. 