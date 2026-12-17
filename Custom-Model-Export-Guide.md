After acknowledging and reading the [Game Limitations](https://github.com/Dodylectable/io_scene_xrm/wiki/Game-Limitations) page, You should be informed on what to expect when modding those games.

After doing all your model work in Blender (Rigging / Materials / Mesh editing etc.) - Here's a quick list of what you have to do:

1. Normalize all of your model's weights and limit their totals to the value the target game supports, Setup your materials' assignments as needed and apply needed modifiers.
   - The game data of a material (Texture names, Blend mode, Shader values, Render flags) lives in **Material Properties > XRM Material**. Exporters read only these values and not the shader nodes. Imported materials have them filled in; For a new material - Fill them in or wire up image textures and press **Set Up From Nodes**. A material that isn't set up exports its own name as the texture name. Angel of Darkness also shows each texture map's `.MAP` name.
2. Only have what you want to export in the Blender scene, Anything you don't want make sure to remove it (Or hide it: Exporters only take visible meshes).
3. Export with the game's exporter (**File > Export > Tomb Raider Remasters / Legacy of Kain Remasters**), See below.
4. Replace the original file with yours (keep a backup) and test it in-game.

## Per Game

| Exporter | Needs the original file? | Output name |
| --- | --- | --- |
| Angel of Darkness `.CHR` | **No** when the armature was imported by this version (It carries the bone data); Optional otherwise | What you type in the file browser (`.CHR` added), Defaulting to the imported character's name |
| Angel of Darkness `.TMT` | The character's `.CHR` (Picked automatically from the import) | What you type, defaulting to the character's name |
| Angel of Darkness `.MSH` | No | The mesh's Shape Hash (Filled in from the import) |
| Soul Reaver I-II / Defiance `.SRM` | **Yes**: Pick the original model in the file browser | Named after the **active object** |
| Tomb Raider I-V `.TRM` | **Yes**: Pick the original model in the file browser | Named after the **active object** |

For the exporters that need the original: Select the original model you're replacing in the file browser and click Export. It copies over the skeleton data (and for TR heads the facial animation) needed to finish exporting. The new file lands next to it, named after the active object so name that object after the model you're replacing.

This guide will be expanded in the future once more features get added.