# Legacy of Kain: Soul Reaver I-II Remastered and Defiance Remastered *plus the original games' files they still ship.*

## Remastered Models (.SRM)
**File > Import > Legacy of Kain Remasters > Soul Reaver I-II Mesh (.SRM)** / **Defiance Mesh (.SRM)**
- **Import Skeleton**: The model's skeleton (Bones named `bone_<segment>` like the classic models' segments).
- **Import LODs** (Defiance): The model's level of detail meshes (named with a `_LOD_<n>` suffix).
- **Import Textures**: Import from the game's folders for this to find them.
- The shader values of a material are in **Material Properties > XRM Material > Soul Reaver / Defiance Shader**.

### Exporting
**File > Export > Legacy of Kain Remasters > Soul Reaver I-II / Defiance Mesh (.SRM)**: pick the **original** `.SRM` you're replacing in the file browser (It supplies the skeleton data); The new file is written next to it named after the **active object**.
- **Export LODs** (Defiance): Every visible mesh is a LOD, ordered by its `_LOD_<n>` suffix. Off = only the first.
- Weights: Up to 3 per vertex in Soul Reaver I-II, 4 in Defiance.

## Original Files
Soul Reaver (`.PCM`), Soul Reaver 2 (`.DRM`) and Defiance (`.X64.DRM`) objects and areas can be imported loose or straight out of the game's `BIGFILE`:
- **Object**: A character or object, with **Import Skeleton**, **Import Animations** and **Root Motion**.
- **Area**: A level unit.
- **Original Animations**: An object's animations onto an armature you already imported.
- When you pick a `BIGFILE`, type the object / unit in **Name (BIGFILE)**.
