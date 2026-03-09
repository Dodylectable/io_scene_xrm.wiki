## Model Related
- You're limited to **65535 vertices per total model**, This is a universal limitation.
- You're limited to the following values for weights per vertex on the games:
  - **2 weights per vertex** for Angel of Darkness Remastered
  - **3 weights per vertex** for Soul Reaver I-II and Tomb Raider I-V Remastered
  - **4 weights per vertex** for Defiance Remastered
- **Defiance** has support for **LOD** *(Level of Detail)* submeshes in a single model, As of now the game developers mostly use **three** levels for them.
## Texture Related
- **Soul Reaver I-II**, **Tomb Raider I-VI** run on **OpenGL** graphics API, **Defiance** runs on **DirectX 11** graphics API instead.
  - `When you convert your normal map to DDS for Soul Reaver I-II or Angel of Darkness make sure the green channel / Y axis is inverted so it looks proper in-game.`
- You can use as many materials you want, You can use custom material names for Defiance and Soul Reaver I-II but you **cannot use custom IDs for Tomb Raider I-V Remastered, you must replace existing IDs**.
- **Soul Reaver I-II** and **Defiance** use colored specular in RGB channels and Gloss in the Alpha channel per the `_S` textures, **Angel of Darkness** uses standard grayscale specular for the most part, some textures do have some colored speculars though.
- When you convert your textures to DDS for **Soul Reaver I-II** and **Tomb Raider I-VI**, Make sure **you have 6 mip maps or less** or else either game won't render your texture.
  - `A current workaround is to open the DDS texture in 010 Editor (or any hex editor) and change the mip map count in the header to 6 as it just won't read the rest anyway.`
  - `You don't have to do that on Defiance as it uses up to 12 mip maps.`
- You're limited to **512x512** for texture dimensions on **Soul Reaver I-II** and **Tomb Raider I-VI**, You can use higher than that on **Defiance** as it uses 2048x2048.
  -  `The texture dimension limitation is hardcoded in the DLLs for each game so you have to come up with a custom solution to make it work universally.`