## Model Related
- You're limited to **65535 vertices per total model**, This is a universal limitation.
- You're limited to the following values for weights per vertex on the games:
  - **2 weights per vertex** for Angel of Darkness Remastered
  - **3 weights per vertex** for Soul Reaver I-II and Tomb Raider I-V Remastered
  - **4 weights per vertex** for Defiance Remastered
## Texture Related
- **Soul Reaver I-II**, **Tomb Raider I-VI** run on **OpenGL** graphics API, **Defiance** runs on **DirectX 11** graphics API instead.
  - `When you convert your normal map to DDS for Soul Reaver I-II or Angel of Darkness make sure the green channel / Y axis is inverted so it looks proper in-game.`
- You can use as many materials you want, You can use custom material names for Defiance and Soul Reaver I-II but you **cannot use custom IDs for Tomb Raider I-V Remastered, you must replace existing IDs**.
- **Soul Reaver I-II** and **Defiance** use colored specular in RGB channels and Gloss in the Alpha channel per the `_S` textures, **Angel of Darkness** uses standard grayscale specular only.
- When you convert your textures to DDS for **Soul Reaver I-II** and **Tomb Raider I-V**, Make sure **you have 6 mip maps or less** or else either game won't render your texture.
  - `A current workaround is to open the DDS texture in 010 Editor (or any hex editor) and change the mip map count in the header to 6 as it just won't read the rest anyway.`
  - `You don't have to do that on either Defiance or Angel of Darkness.`
- You're limited to **512x512** texture dimensions for **Soul Reaver I-II** and **Tomb Raider I-V**, You can use higher than that on **Defiance** and **Angel of Darkness**.
  -  `The texture dimension limitation is hardcoded in the DLLs for each game so you have to come up with a custom solution to make it work universally.`