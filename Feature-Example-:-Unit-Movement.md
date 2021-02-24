# Unit movement

A *Unit* is understood to be an *Object* that can move, interact with other *Objects* in some way, be controlled by a player or AI, and be destroyed. In this case we are interested in *Movement*, how is it done?

There are four elements at play: the **AI** data component, the **Movement** data component, the **Movement Updater** *Worker* and the **Order Movement Processor** *Worker*.

- AI data contains an *Object*'s current Order and data associated with that Order. It thus also *enables* that Object to be affected by AI-related *Workers*.
- Movement data contains movement stats, and the *Object*'s current destination (not necessarily where the AI *wants* to go, but where it's heading to *right now*, possibly as part of a broader pathfinding algorithm)
- The Movement Updater *Worker* simply iterates over every *Object* that owns a Movement data component and **a Transform data component**. It checks the related destination data, stats, and moves the *Object*'s Transform data component's position attribute accordingly.
- The Order Movement Processor iterates over *Objects* that own an AI data component and a Movement data component. As its name implies it updates the Movement component depending on where the AI "wants" to go (towards an ordered position, towards a targeted enemy...)

While the data components get detected automatically, the *Workers* must be added to the *Match* construction code (which is part of a broader flaw of the framework I'll touch on later). Note that the *Workers* in this case do not have to be separate - you could totally make a single one that does both the AI -> Movement data work, and the Movement data -> Position / Transform change work. However, the more granular your *Workers* are, the easier it is to reuse them for other features, and the easier it will be to **parallelize** simply because each *Worker* will have fewer dependencies.