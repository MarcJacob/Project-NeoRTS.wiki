# Spawning ~~units~~ Objects from some ~~buildings~~ * other Objects*

Implementing this feature took two elements:

- A data component I would call the *Periodic Spawner Data* component, containing the *spawn period*, the *current spawn cooldown* and *Object Type ID* we want to spawn
- A worker to update these components and trigger the actual spawning

If you've read about Workers, you know that, by design, they never maintain a reference to any *Managers*. In order to allow Workers to spawn objects, they are able to get a reference to a Queue of *Spawn Request* structures which contain data you would expect like the *Object Type*, the *Position*... later I want to make these requests more dynamic by allowing them to overwrite any default values the *Object Type* might have (such as spawning at a certain position *with only half the normal health* for example).

Our new *Worker* then simply implements the *Work* stage of the pipeline in order to iterate over every *Object* with the relevant components (*Periodic Spawner Data* and *Transform* for positioning the spawned objects). Their *current spawn cooldown* gets updated, and if it's found to be below 0, then it gets reset back to the value of *spawn period* and a single spawning request for the relevant *Object type* is logged to the *Spawn request queue*. Not counting all the more abstract things I had to implement to get it to work, it must have taken me... 10 minutes of work ?
