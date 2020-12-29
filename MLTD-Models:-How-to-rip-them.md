So, you want your favourite Million Live idol(s) do something for you in Blender, but you don't have them in the first place. What to do?

# Rip 'em, but don't tear 'em

Like other mobile games, MLTD does not store all models in your local storage, understandably to save space from gacha models you don't get (yet). Instead, assets are streamed dynamically from Bandai Namco servers to your local storage. You can use downloaders like [KinoMyu's downloader](https://github.com/KinoMyu/MLTD-Asset-Downloader) to get the asset list from the servers and siphon the asset files.

![MLTD Asset Downloader screen](https://user-images.githubusercontent.com/26211033/103252399-49ba9080-49af-11eb-8ff4-21bceaab3419.png)

In the asset tree, you want to find two folders called **cb** and **ch** and download them. These two folders contains body mesh and head mesh for all 3D characters from the game, respectively.

Once the download completed, you should get `.unity3d` files which nests the meshes and the textures. You can use your favourite Unity asset ripper of choice to open and extract the models from the package. Make sure you're exporting the models as `.fbx` or `.obj` file, of which something Blender can read and import.