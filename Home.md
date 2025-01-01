This is the beginning of the documentation needed to create custom scenes and modify existing ones. All this information so far is exclusive to the editor after following the [decompilation guide by Peliex.](https://github.com/Peliex/ATLYSSModdingDocumentation/wiki/Setup) Information is still incomplete but over time more stuff will be added.

[mapData](https://github.com/reddohme/AtlyssSceneInformation/wiki/mapData_) must be written prior to attempting to load the scene via teleport.

Scene Hierarchy Example:

map_*SCENENAME*.unity
> * [_MapInstance](https://github.com/reddohme/AtlyssSceneInformation/wiki/_MapInstance---Zone-Types)
> * [Spawnpoint](https://github.com/reddohme/AtlyssSceneInformation/wiki/Spawnpoint)
> * [_Environment](https://github.com/reddohme/AtlyssSceneInformation/wiki/_Environment)
> * [_NAVMESH](https://github.com/reddohme/AtlyssSceneInformation/wiki/_NAVMESH) (Needed for Wandering Creeps)
> * [Creep Spawner / Creep Arena](https://github.com/reddohme/AtlyssSceneInformation/wiki/Creep-Spawner-amd-Creep-Arena) (Enemies / Training Dummies)
> * [_entity_portal](https://github.com/reddohme/AtlyssSceneInformation/wiki/_entity_portal)
> * [entity_gatedoor](https://github.com/reddohme/AtlyssSceneInformation/wiki/_entity_gatedoor)
> * [_interactTrig](https://github.com/reddohme/AtlyssSceneInformation/wiki/_interactTrig)
> * Map Visual Override Trigger (Optional)

See Also:


[Pattern Instance Manager](https://github.com/reddohme/AtlyssSceneInformation/wiki/Pattern-Instance-Manager) (Used by Dungeon zones)
