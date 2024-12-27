A Spawnpoint is an empty object place in the scene to signify where a character will teleport on entering a zone via teleport, whether it be by the Recall spell or an _entity_portal. It has the script Spawn Point attached to it and that script has 2 editable variables.

* Map Instance Spawn Point
> * Spawn Point Tag (string)
> > An identifier unique to the scene, this will be the name of the spawnpoint and what should be referenced when using a teleporter.
> * Map Instance (Object defined by User)
> > The specific [_mapInstance](https://github.com/reddohme/AtlyssSceneInformation/wiki/_MapInstance---Zone-Types) for the scene the spawnpoint is attached to.

Multiple spawn point entities can be used per map so long as they are unique within the _mapInstance.