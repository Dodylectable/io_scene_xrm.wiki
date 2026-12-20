Everything for **Tomb Raider: The Angel of Darkness** (The remaster's `_HD` files and the original ones it still ships). Game files live under `Tomb Raider IV-VI Remastered\6\`: characters in `DATA\CHAR`, levels in `DATA\MAPS`, HD textures in `TEX`, texture lists in `AREA`.

## Characters (.CHR)
**File > Import > Tomb Raider Remasters > Angel of Darkness (Remastered) Mesh (.CHR)**

What you get:
- An **armature** with the character's skeleton.
- `Skin_<NAME>`: the body, weighted to up to 2 bones per vertex.
- `Mesh_<NAME>`: every other block (head, hands, hair, props...), each following **one** bone. Names come from the hashes the game uses (`Mesh_LARA_FACE`, `Mesh_LARA_EYE_LEFT`, ...); an unknown hash shows as hex (`Mesh_1A2B3C4D`). Renaming a block renames its hash too; the **Angel of Darkness Name Hash** panel (N sidebar > Tomb Raider) shows the hash a name gives.
- **Attachment Empties** for the attachment nodes (Lara's eyes, Kurtis's bag, the cops' visor...), parented to their bone at the node's pivot, with their meshes parented to them. Rotate an Empty to aim an eye.
- Materials with their game data in **Material Properties > XRM Material** (texture name, ticked maps) and its **Angel of Darkness** sub-panel (render flags, `.MAP` names).
- Textures, when importing from the game's folders and **Import Textures** is on.

### Bone data
The import stores everything the `.CHR` keeps per bone so you can export without the original file, and edit it:
- **Bone Properties > Angel of Darkness** (any mode, Pose Mode included):
  - **File Order**: where the bone goes in the file among its siblings (new bones go last).
  - **Collision Sphere**: the bone has a collision sphere (hit tests, projectiles, bounds), with its **origin** and **radius**.
  - **No Animation Track**: animations skip this bone.
  - **Physics Driven**: posed by the game's physics (ponytail, ropes). The physics themselves are set up by the game per character, not stored in the file.
  - **Hand Pose**: a finger, held at its rest pose while the character's hand pose is overridden.
  - **Flag 0x40** (always set with the collision sphere, unused as far as we know) and **Other Flags** keep any bits the panel doesn't name.
  - **Bind** (sub-panel): the **Bind Rotation** and **Bind Correction** matrices. Leave them alone unless you know why.
- **Armature Properties > Angel of Darkness**: the skeleton flags and the **attachment chains** (which bone each chain hangs off), with the nodes on each.
- **Object Properties > Angel of Darkness Attachment** (on an attachment Empty): its chain, order, stack flags and the pivot / rotation / translation / scale values. Moving the Empty in Object Mode moves its pivot (**Imported Location** remembers where it was).

You can move bones in Edit Mode (custom proportions): moved bones get a new bind, untouched ones are written back exactly as they were.

The game draws an `_HD` character on the skeleton of its original file: `LARA_HD.CHR`'s meshes are posed by `LARA.CHR`'s bones, and the skeleton stored in `LARA_HD.CHR` is never used. So custom proportions don't show in game yet: the HD meshes are drawn on the original bones and look malformed. The exporter warns when you export an `_HD` file with moved bones. Exporting the original format too is planned.

## Morph Targets (.TMT)
**Import > Angel of Darkness (Remastered) Morph Target (.TMT)** adds the morphs as **Shape Keys** (`Basis`, `Key 1`, ...) on the block they belong to (Lara's `Mesh_LARA_FACE`).

They're exported with the character (**Export Morph Targets**), or alone with **Export > Angel of Darkness (Remastered) Morph Targets (.TMT)** for a face you only re-shaped (same vertex count and order as imported). Its **Reference .CHR** defaults to the character the armature came from; pick another with the eyedropper (the browser lists `.CHR` files too).

## Animations (.CAL / .GMX)
**Import > Angel of Darkness (Remastered) Animations (.GMX / .CAL)** with the character's armature active. Pick a level `.GMX` (or a loose `.CAL`); each animation becomes an **Action**.
- **Animation Set**: the set inside the `.GMX` (e.g. `LARA`, `LARA_CS_10_8`). Empty = the one matching the character.
- **Name Contains**: only animations whose name contains this.
- **Mirrored Copies**: also the `_MIRROR` animations (left / right swapped copies of others).
- **Root Motion**: the skeleton also moves and turns the way the animation moves the character in game (walks, runs, turns, climbs, vaults). Off, every animation plays in place, as stored.

The eye Empties are keyed in the same Action (they turn during cutscenes and some moves). The timeline follows the Action you pick (toggle in the Dope Sheet header).

## Levels (.GMX)
**Import > Angel of Darkness (Remastered) Level (.GMX)** (from `DATA\MAPS`): rooms, static objects, background scenery, lights, nodes (character locations, triggers, cameras... as Empties carrying their data) and, with **Characters**, the characters placed on their nodes. **HD Meshes** uses the remaster's `.MSH` replacements like the game does. **Game Shading** reproduces the game's lighting (off = plain Principled materials).

What a level import doesn't cover yet (collision, events, scripts, cameras, visibility) and what level export would need is listed in [[Research Status]].

## HD Static Meshes (.MSH)
`DATA\MESHES\<number>.MSH` are the remaster's replacements for level objects and some rooms. Import and export them from the same menus; the exporter names the file after the mesh's hash (filled in from the import). The material of each part comes from **XRM Material > Angel of Darkness > MSH Material** (or is matched from the diffuse texture).

## Exporting a Character
**File > Export > Tomb Raider Remasters > Angel of Darkness (Remastered) Mesh (.CHR)**

1. Make sure the character's meshes are visible and everything else is hidden or removed.
2. Type the file name: it's the character's name in the game (`LARA_HD.CHR` replaces Lara's HD model). It defaults to the character you imported; `.CHR` is added if you leave it out.
3. Options:
   - **Reference .CHR** (optional): an original `.CHR` to take the materials, the block order and (if your scene has no `Skin_` object) the body from. Needed only for armatures imported by older versions of the add-on or made by hand (no bone data). Type or paste its path, or click the eyedropper next to the field and then the `.CHR` in the file list (the file name you're exporting to stays).
   - **Rebuild Materials and .MAP**: write the materials from your scene and the `<NAME>.MAP` texture list next to the `.CHR` and into `Game\AREA`. Off keeps the reference's materials (geometry-only edits). Always on without a reference.
     The names come from the material panel only (the shader nodes are not read): **XRM Material > Angel of Darkness > Remaster textures** shows the entry of every ticked map. They follow **Texture** as `<Texture>_D` (Diffuse), `_S` (Specular) and `_N` (Normal), the naming the game's own characters use, until you type another name: the game shares some specular and normal maps between materials (e.g. Lara's eyes), and the import fills those in, so an unchanged character exports the original names. On materials from older .blend files, **Fill In .MAP Names** fills empty fields. Names are at most 15 characters.
   - **Export Morph Targets (.TMT)**: write `<NAME>.TMT` for the block with shape keys.
4. Copy your new textures (512x512 BC7 `.DDS`, named like the `.MAP` entries) into `Game\TEX`.
5. Read the warnings Blender shows (and the System Console): missing textures, the HD texture budget, morph vertex counts.

Rules of thumb:
- `Skin_` objects are merged into the one weighted body block; every other mesh is a single-bone block (weight it to one bone).
- Meshes parented to an attachment Empty follow that node (eyes). Keep them close to the Empty: they turn about it (the exporter warns when a mesh is far from its node). The Empties export where they sit however they're parented (to their bone, the root, the armature). A mesh that is on no Empty and no armature exports where it sits in the scene.
- Keep the hashed names of the blocks the game looks for: `Mesh_LARA_FACE` (morphs), `Mesh_LARA_EYE_LEFT` / `_RIGHT`, `Mesh_LARA_FRINGE_CLOTH_H` / `_S` (hair cloth).

See [[Game Limitations]] for the hard limits.
