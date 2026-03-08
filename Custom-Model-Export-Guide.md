After acknowledging and reading the [Game Limitations](https://github.com/TheDodylectableX/io_scene_xrm/wiki/Game-Limitations) page, You should be informed on what to expect when modding those games.

After doing all your model work in Blender (rigging / materials / mesh editing etc.) - Here's a quick list of what you have to do:
1. Normalize all of your model's weights and limit their totals to the value the target game supports, Setup your materials' assignments as needed and apply needed modifiers.
   - `The plugin only takes the material name and the parts of the model assigned to it and doesn't copy over any material properties.`
2. Only have what you want to export in the Blender scene, Anything you don't want make sure to remove it.
   - `SOUL REAVER / DEFIANCE ONLY: During export, Select the original model that you're planning on replacing then click the export button`
   - `This is important so it copies over the original skeleton data needed for it to finish exporting, I will come up with a workaround for this later`
3. Rename your custom model to the one you wanted to replace then actually replace the original file and test it in-game.

This guide will be expanded in the future once more features get added.