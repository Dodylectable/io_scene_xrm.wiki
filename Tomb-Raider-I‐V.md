# Tomb Raider I-III and IV-VI Remastered. Per game folder (`1`-`5`): `DATA` levels, `ITEM` remastered models (`.TRM`) and IV-V lip sync (`.TRL`), `TEX` HD textures.

## Models (.TRM)
**File > Import > Tomb Raider Remasters > Tomb Raider I-V Mesh (.TRM)**
- **Blender Orientation** + **Scale**: Stand the model up (The games are Y-down) and scale it to meters under a `<name>_Root` Empty. Exporting from under that root writes the original coordinates back so leave it on for round trips.
- **Skeleton From Level**: Finds the object this model replaces in the game's levels and skins the model to that skeleton (One bone per joint named like the model's vertex groups). Lara's outfits, hands, holsters and hair parts get Lara's / the hair's skeleton.
- **Animations**: With the level skeleton, Every animation of the object as an Action (30 FPS keys). To add another level's set later, use the [Animations](#animations) importer.
- **Root Motion**: The skeleton also travels the way the game moves the object during each animation (Forwards, or backwards / sideways for Lara's backsteps, sidesteps and shimmies). Jump arcs and falls aren't stored in the animations so those stay in place.
- **Assemble Lara** (On by default): Lara's parts share one skeleton. See [Lara](#lara) below.
- **Import Face Rig**: For rigged heads (`LARA_HEAD.TRM`, `VON_CROY_HEAD.TRM`, Other characters' cutscene heads) The face joints become an armature and the head's built-in animation an Action.

### Lara
In the remasters, Lara is drawn from separate models: An **outfit** (Plus hands and holsters) on her body skeleton, A **head** with its own face rig and **hair** that the game simulates from a point on her head. With **Skeleton From Level** and **Assemble Lara** on:
- Picking an **outfit** also imports the head and hair the game draws with it. The classic outfits get `LARA_HEAD` + `HAIR_BRAID`, The young outfits `LARA_YOUNG_HEAD` + two `HAIR_PIGTAIL`s, The sub suit `LARA_CREEPY_HEAD` without hair and I-III `HEAD_IDLE` + `OUTFIT_HAIR`. Pick a head or hair yourself to use that one instead.
- Everything goes on **one Lara skeleton** (`<OUTFIT>_Rig`) so her animations move the head and hair with the outfit. The head keeps its face rig (It's neck and head joints follow Lara's bones) and it's idle face animation still plays. With **Import Face Rig** off the head is skinned straight to Lara's bones instead.
- The hair hangs from her head bone where the game attaches it. It's posed hanging down at rest because the game swings it with physics.
- With a Lara skeleton (or anything under it) **active**, importing just hands, holsters, a head or hair adds them to that Lara.
- You can multi-select (Ctrl+click) the parts in the file browser; They're assembled in one go.

### Animations
**Import > Tomb Raider I-V Animations (Level / .TRM)** with a skeleton active (a `.TRM` imported with **Skeleton From Level**, An assembled Lara or a level entity's rig). It adds an object's animations from any level as Actions named `<OBJECT>_<LEVEL>_ANIM_<number>` so sets from several levels can sit side by side.
- Pick a **level** (`.PHD` / `.TR2` / `.TR4` / `.TRC`), or a `.TRM` to use the level its skeleton comes from.
- **Object**: Whose animations (`LARA`, `DOG`, `BADDY_1`, etc. or the object's number). Empty = the object the skeleton was built for. The skeletons have to match: Lara's animations only go on Lara.
- **Animations**: Which ones by number, e.g. `0-20, 38`. Empty = all.
- **Root Motion**: As above.
- With Lara's head rig active the animations go on Lara.

Each Action keeps the game's state, Next animation and next frame in its custom properties.

### Lip Sync (.TRL, IV-V)
**Import > Tomb Raider IV-V Lip Sync (.TRL)** with a head's armature active: The face animation of one cutscene voice line, as an Action. Lara's are `LARA_HEAD_<track>.TRL`.

### Exporting
**File > Export > Tomb Raider Remasters > Tomb Raider I-V Mesh (.TRM)**: Pick the **original** `.TRM` you're replacing in the file browser; The new file is written next to it named after the **active object**.
- **Head Model**: Copies the facial animation block from the original, so a custom head skinned to the original face rig keeps its photo mode expressions (the original must be a head).
- **HD Model**: The vertex layout with full-precision UVs (added in the Challenge Mode update).
- Object IDs can't be added, only replaced: the game picks a model by its object's name (see [[Game Limitations]]).

## Levels (.PHD / .TR2 / .TR4 / .TRC)
**Import > Tomb Raider I-V Level** imports a level as two sets you switch with the eye icon in the Outliner:
- **HD Set**: The remaster's HD rooms (from `<LEVEL>.TRG`) and HD models.
- **Original Set**: The classic rooms, static meshes and the level's own models.
- **Show** picks the one that starts visible; **Game Shading** reproduces the games' baked lighting (off = plain Principled materials); **Entities and Models** places every entity, moveables posed on their first animation frame.

Rooms that only exist as flip-map states (They replace another room at run time) go into hidden `_Flipped` collections so they don't Z-Fight.
