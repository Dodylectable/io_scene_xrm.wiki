## Model Related
- You're limited to **65535 vertices per total model**, This is a universal limitation.
- You're limited to the following values for weights per vertex on the games:
  - **2 weights per vertex** for Angel of Darkness Remastered
    - *(Only in the `Skin_` submesh; Every other submesh follows a single bone)*
  - **3 weights per vertex** for Soul Reaver I-II and Tomb Raider I-V Remastered
  - **4 weights per vertex** for Defiance Remastered
- **Defiance** has support for **LOD** *(Level of Detail)* submeshes in a single model, As of now the game developers mostly use **three** levels for them.

### Angel of Darkness
- A run *(One material's piece of a submesh)* holds at most **32767 indices**; More hangs the loading screen, The exporter splits big material groups for you and warns when it can't.
- A material uses at most **4 texture slots** (Diffuse: `_D`, Specular: `_S`, Normal: `_N`). The game doesn't check this or any texture index: A bad one crashes when the material is drawn, The exporter validates both.
- Submesh and bone IDs are ***name hashes***. The game finds Lara's face, eyes and cloth fringe by those hashes so keep their names (`Mesh_LARA_FACE`, `Mesh_LARA_EYE_LEFT`, etc.). A submesh the HD model doesn't have is drawn from the classic model instead.
- **Morph Targets** (`.TMT`) only apply when their vertex count matches the submesh's **exactly**. Hard edges and UV seams split vertices on export so keep the face's topology and seams as imported.
- The HD face's morphs are tied to the `LARA_FACE` hash whatever the `.TMT` itself names.
- Hair / Cloth physics aren't stored in the model: The game sets them up per character. The fringe works through the `LARA_FRINGE_CLOTH_H` / `_S` submeshes; Leave them in *(or replace them with empty placeholders)* or the classic fringe shows up.

## Texture Related
- **Soul Reaver I-II**, **Tomb Raider I-VI** run on **OpenGL** graphics API, **Defiance** runs on **DirectX 11** graphics API instead.
  - `When you convert your DirectX normal map to DDS for Soul Reaver I-II or Angel of Darkness make sure the green channel / Y axis is inverted so it looks proper in-game.`
- You can use as many materials you want, You can use custom material names for Defiance and Soul Reaver I-II but you **cannot use custom IDs for Tomb Raider I-V Remastered to not cause issues with the levels so you must replace existing IDs**.
- **Soul Reaver I-II** and **Defiance** use colored specular in RGB channels and Gloss in the Alpha channel per the `_S` textures, **Angel of Darkness** uses standard grayscale specular for the most part although some textures do have some colored speculars.
- When you convert your textures to DDS for **Soul Reaver I-II** and **Tomb Raider I-VI**, Make sure **you have 6 mip maps or less** or else either game won't render your texture.
  - `A current workaround is to open the DDS texture in 010 Editor *(or any hex editor)* and manually change the mip map count in the header to 6 as it just won't read the rest anyway.`
  - `You don't have to do that on Defiance as it uses up to 12 mip maps.`
- You're limited to **512x512** for texture dimensions on **Soul Reaver I-II** and **Tomb Raider I-VI**, You can use higher than that on **Defiance** as it uses 2048x2048.
  - `The texture dimension limitation is hardcoded in the DLLs for each game so you have to come up with a custom solution to make it work universally.`
- You're limited to **BC7** texture compression on **Soul Reaver I-II** and **Tomb Raider I-VI**, For **Defiance** you have **BC1 (DXT1)** and **BC3 (DXT3)**.
  - `Wrong compression used will result in garbage rendered instead.`

### Angel of Darkness
- A character's texture list is `Game\AREA\<CHARACTER>.MAP`, The exporter writes the `.MAP` next to the `.CHR` and into `AREA` when it can find it.
- Every zone holds **767 unique HD textures** at most shared between Lara, Kurtis, the weapons, the level and every character in it. Going over crashes the level on load. Reuse texture names that are already loaded where you can; The exporter estimates the budget per zone and warns.
