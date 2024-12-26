# _MapInstance
For ease of understanding any specific variables or examples are taken from the Sanctum scene (map_hub_sanctum)
> This is an empty object in hierarchy containing the script "Map Instance", this is used to define some necessary information about the scene.
* Scene Map Info
> * Map Name (String)
> * Zone Type (Safe, Field, Dungeon, Arena)
> * Instance World Time (Day, Night, Null, Variable in runtime)
> * Instance Clock Setting (AM, PM, Variable in runtime)
> * Instance Time (1-12, increase by 1 every 40seconds, whenever it goes over 12 it swaps AM/PM and resets to 1. Variable in runtime)
> * Is Weather Enabled (Boolean, Variable in runtime, see "Weather Conditions" under "Map Visuals")
> * Unload Map if Empty (Boolean, Only False on Sanctum scene)
> * Is Hub Map (Boolean, Only true on Sanctum scene)

***

* Instance Spawn Points
> * This defines various spawn points, the list is generated on runtime using "Spawnpoint" entities in the scene.
> 
> For example: Sanctum has 3 Spawnpoint entities, **outerEntrance** (Where you spawn when teleporting in from OuterSanctum map using Teleport pad.), **respawnPoint** (Where you spawn upon dying in a field zone or falling off of sanctum), and **startPoint** (Where you spawn upon loading the game)
* Peers in Instance (Tracks players within the scene.)

***

* Environmental Objects
> * Environment Group (Object defined by User)
> > In all scenes in the game this is defined by an "_Environment" empty that contains all meshes, weather effects, entities, skybox objects, and directional lights. While this does contain entites such as placeholder NPCs, that does not apply to entities with deeper logic attached to them such as Angela, Vivian, Enok, Sally, Spike, Skirt, the Vanity Mirror, Creep Spawners like the Training Dummmies, or chests.
> * Terrain Collider (Object defined by User)
> * Environment Scale (Variable)
> > Scales everything defined by the Environment Group. This can be adjusted before runtime, but has no effect if adjusted during runtime.

***

* Map Visuals (Static)
> > These objects in the base game are stored under the _Environment group in _skyboxObject for most scenees. Since Sanctum doesn't unload when you're in another zone, it's very possible that all zones that all field zones utilize the same skybox and variables.
> * Skybox Camera (Defined by User)
> * Skybox Cam Fog Params (Defined by User, It is a script attached to Skybox Camera.)
> * Directional Light Obj (Defined by User)
* Map Visuals (Expandable)
> * Day/Night Cycle Conditions
> > This contains various color options for the Sky, Fog, Ambient, and Directional Light. As well as specific colors and Directional Light rotation for those during Night time. 
> * Fog
> * Fog Mode (Exponential Squared, Exponential, Linear)
> * Skybox_fog Density (Default 0.03, Float)
> * Main Cam_fog Density (Default, 0.003, Float)
> * Enable Fog (Boolean)

***

* Weather Conditions
> * Weather Particle System (Object defined by User)
> * Chance for Weather (Range 1-100, Chance per every in game hour, assuming that its outside of the buffer time.)
> * Weather Interval Buffer (Default 195, In Seconds, amount of time in between weather changes.)
* Use Override Visuals (Boolean, Variable in runtime)
> * Enabled when within a **Map Visual Override Trigger** volume
* Day Time Particles (List)
* Night Time Particles (List)

***

* Map Audio
> * Weather A Src (Object defined by User, audio source to play during weather event.)
> * Day Ambience (List)
> * Night Ambience (List)
* Music
> * Null Music (Object defined by User)
> * Daytime Music (Object defined by User)
> * Night Music (Object defined by User)
> * Action Music (Object defined by User)
> * Time Before Music Start (Default 12.5, Float)
> * Play Action Music (Boolean)






# Zone Types
This designates what kind of zone a scene is. This variable is set in the "_MapInstance" object in hierarchy.
* Safe (Hub Zone, Sanctum is only safe zone currently in the game.)
> This type of zone houses NPCs and does not contain Enemy AI.
* Field (Outdoor Combat Zones)
> This type of zone houses enemies, these enemies utilize an AI Navemesh to wander unless targeting a player. Dying in this zone respawns the player back at Sanctum. Using the Recall spell in this zone will allow you to teleport back into the spot casted from the portal in Sanctum.
* Dungeon (Indoor Combat Zones)
> This type of zone houses enemies, enemies are spawned in by area triggers exclusively to fight the player, if the player dies enemies utilize an AI Navmesh to wander in the area they were summoned. Dying in this zone respawns the player in a specific respawn point for the dungeon. Starting room is randomized between each visit. Using the Recall spell in this zone ends the dungeon and resets it for next visit.
* Arena (Dedicated PVP Zone, only enabled on multiplayer.)