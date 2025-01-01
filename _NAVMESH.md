Navmeshes are meshes used by the creep spawner entities to designate areas where creeps and wander or pathfind through.
How they're created with with a generic mesh using the Mat_AINav material located in the resources/_graphics folder
In editor this material appears as a bright shadeless orange, during runtime the material is made invisible.


These meshes are located outside of the _environment group and are not networked, and there is no special script or perminater on them. All the scripted functionality is located within the creep spawner entity.

What Navmeshes look like in editor:
![Unity_fGKhyWc2MZ](https://github.com/user-attachments/assets/e64cc9b0-76f2-49e4-9422-dd342779d71e)

