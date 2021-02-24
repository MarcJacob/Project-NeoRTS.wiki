# UI Modules

Making a Game that turns out to be more of a Framework means that the UI is left in a very uncertain state. You might make a new element, and notice you need to reuse it in multiple places, have variants of it, or change it in depth without affecting the rest of the interface. With this in mind and the personal rule I have of *never* mixing *Representation* code with actual *Work code* (Frontend / Backend, or *View/Controller* design as you might call it), I came up with the *UI Module* system.

A *UI Module* represents a single "unit" of interface. It might be a single element with special functionality you might reuse many times over on the same screen (Unit HP bars for example), or a more complex element that could be used only in a single place, or a mix of both.

Each *Module* exists in the project assets as a Prefab object. The parent object (usually a *Canvas*) must contain a Unity *Component/Monobehaviour* script of a type that derives from *UIModule*. It must also be placed within the *Resources/UI/Modules/* folder.

Beyond that, the exact code a *Module* contains is extremely flexible, but the point is usually to build a class with the ability to call events things can register to. That way, they can be used productively by whatever backend code (usually a *Client State*) created them. *UIModule* such as it is a completely empty *abstract* class.

## UI Manager

To make use of *UIModules*, a special *GameClient*-wide *Manager* called *UIManager* takes care of automatically loading every single valid *Module* within the correct folder into memory and making them easily accessible through type, name, or both depending on what type / variant of a type we want to use. Then, UI users can simply call one of the overloads of *GetUIModule* which searches for and instantiates the appropriate *Module* if it exists. It then returns a reference to it. 
For now, whatever calls this is entrusted with *caching* the reference to the *Module* they have just created and *Destroying* it. The initial idea though was for that to somehow be done automatically, depending on a "lifetime" parameter passed when getting the *Module* (it would work with the fact most *Modules* get destroyed when the current *Client State* ends or when a specific *Pawn* dies. More on *Pawns* later). That way, given that most *Modules* can only be interacted with by registering to events, users of these modules would not even need to keep a cached reference to them. Get the module -> Register for events -> Forget about it would be the go-to for most cases.

Note that *all* instantiated *UIModules* get parented to the global *\[UI ROOT\]* object in order to not clog up the hierarchy (especially in the case of *Pawn UI Modules*, which are not parented to the same object. More on those in the *Pawn System* section).