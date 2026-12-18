First open **Window > Toggle System Console**: every importer and exporter prints what it read, wrote and warned about.

## Angel of Darkness
**The level crashes while loading after my export.**

Too many unique HD textures in a zone (767 at most, shared with Lara, Kurtis, the weapons, the level and every character). The exporter warns about it ("Likely to crash on load"). Reuse texture names that are already loaded or overwrite existing `.DDS` files instead of adding names.


**The loading screen hangs.**

A material points at a texture the `.MAP` in `Game\AREA` doesn't have (the game kept the old `.MAP`), or a run is over 32767 indices. Copy the exported `.MAP` into `Game\AREA`; read the exporter's warnings for the run limit.

**A texture shows as flat grey / the default texture.**

The `.DDS` is missing from `Game\TEX` or isn't 512x512 BC7 with 6 mip maps.

**The face morphs (blinking, photo mode faces) stopped working.**

The face must keep the `LARA_FACE` hash (`Mesh_LARA_FACE`) and the `.TMT` must have exactly the block's vertex count. A morph whose count differs is skipped (the exporter warns). Don't add seams or hard edges to the face.

**The classic (low quality) face, eyes or fringe show up on my HD model.**

The HD model lacks a block with that hash, so the game draws the classic one. Keep the names (`Mesh_LARA_FACE`, `Mesh_LARA_EYE_LEFT` / `_RIGHT`, `Mesh_LARA_FRINGE_CLOTH_H` / `_S`), or keep empty placeholder blocks with those names to hide them.

**"Nothing to take the skeleton from" when exporting.**

The armature was imported by an older version of the add-on (or made by hand), so it has no Angel of Darkness bone data. Pick the original `.CHR` as **Reference .CHR**, or re-import the character.

**The eyes look in the wrong direction / don't move.**

The eyes are Empties (one per eye) with the eye meshes parented to them. Rotate the Empty, not the mesh. Their keys live in the armature's Action; picking another Action on the armature picks it for the eyes too.

## Tomb Raider I-V
**My custom model is invisible / the old one still shows.**

The game picks a model by its object name: export it under the exact name of the model you're replacing (the active object's name) and replace the file in `ITEM`.

## Soul Reaver / Defiance
**The export fails or the model explodes in game.**

Pick the original `.SRM` in the file browser (it supplies the skeleton), keep the weights within the game's limit and normalised, and name the active object after the model you're replacing.

## Textures don't load in Blender

Import from inside the game's folders (the importers look for textures relative to the file), with **Import Textures** on.
