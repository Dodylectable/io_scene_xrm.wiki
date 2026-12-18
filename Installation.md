## Requirements
- **Blender 4.X**
  - *This plugin has been developed and tested on version 4.5 LTS.*
- The **Steam** versions of the games
  - *Other versions are untested but should work.*

## Installing
1. Download the repository as a `.zip` (Code > Download ZIP) or a release zip.
2. In Blender: **Edit > Preferences > Add-ons**, The drop-down at the top right > **Install from Disk...**, and pick the zip.
3. Tick the add-on (**Legacy of Kain and Tomb Raider Remasters Modding Plugin**) if it isn't already.

Updating: Remove the old version first *(or overwrite its folder in `%APPDATA%\Blender Foundation\Blender\<version>\scripts\addons\io_scene_xrm`)* then restart Blender.

## Where Everything Is
- **File > Import > Tomb Raider Remasters / Legacy of Kain Remasters**: Every importer.
- **File > Export > Tomb Raider Remasters / Legacy of Kain Remasters**: Every exporter.
- **Material Properties > XRM Material**: The game data of a material (It's texture names, Blend mode, Soul Reaver / Defiance shader values, Angel of Darkness render flags).
- **Bone Properties > Angel of Darkness** and **Armature (Data) Properties > Angel of Darkness**: A character's bone data.
- **Object Properties > Angel of Darkness Attachment**: On an attachment Empty (The eyes, props).
- **3D View sidebar (N) > Tomb Raider > Angel of Darkness Name Hash**: Calculate hashes for names.
- **Dope Sheet / Timeline header**: The *Timeline Follows Action* toggle *(The scene's frame range follows the Action you pick)*.

## Tips
- Importers print what they read in the **System Console** (Window > Toggle System Console), handy when something looks wrong.
- Import from inside the **game's folders** when you want textures: The importers find them relative to the file.
- Every importer lays out its options the same way: The name fields first then **Scale** then the other values and then the checkboxes.