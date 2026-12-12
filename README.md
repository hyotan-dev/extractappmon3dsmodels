# Extract Appmon 3D models from the 3DS game

How to extract the 3D models from [Digimon Universe Appli Monsters](https://wikimon.net/Digimon_Universe_Appli_Monsters_(3DS)) for Nintendo 3DS.

## Extract the files:

Extract the RomFS. You can use [Azahar](https://github.com/azahar-emu/azahar/releases):  
- Choose the folder with the game ROM.  
- Right click on the game → dump RomFS.

The RomFS folder will open after being extracted. The models are in `data\battle\appmon`.  
Each Appmon has a folder with its ID. For example, `apm001` is Gatchmon. [Here's a list with all the Appmon IDs](https://github.com/hyotan-dev/extractappmon3dsmodels/wiki/Appmon-IDs).  
There are many files in each folder, but we only need two: model (called `apm[id]_motion.nwanm`) and animations (`apm[id]_motion.nwanm`).

## Decompress:

The animation files can be used right away, but the models must be decompressed. There are two methods:  

### Method 1:

- Open [my online LZ11 decompressor](https://hyotan-dev.github.io/lz11-decompressor/).  
- Choose the model file (example: `apm001_model.nwmdl`), and save the decompressed copy.  

### Or, Method 2:
- Install and open [Every File Explorer](https://github.com/PabloMK7/EveryFileExplorer/releases).  
- Go to `tools → compression → common compressors plugin → LZ11 → decompress`. Choose the model file and save the decompressed copy.  
- You can delete the compressed model file, we won't use it anymore.  

## Convert the files:
- Install and open [CTR Studio](https://github.com/MapStudioProject/CTR-Studio/releases).
- Go to file → open and select the decompressed model.
- On the upper left corner, check the "add files to active editor" box.
- Then go to file → open and select the animation file.
If you click on the model name, you can see it in the viewport. If you expand the animation file and go to "skeletal animations", you can play the animations. Appmon models are too big, so feel free to zoom out.
- Right click on the model → export → save it (as `.gltf`).
*IF CTR Studio crashes, try to export it as `.dae` instead.*
- Right click on the animation you want (e.g. `apm001_stay_lp`) and go to export, BUT before saving, replace `.anim` at the end of the file name with `.smd`.

Note: Appmon models don't have walking animations.

## Import into Blender:
- Download [Source Tools for Blender](https://developer.valvesoftware.com/wiki/Blender_Source_Tools#Installation).
- Open Blender and install it (edit → preferences → arrow on upper right corner → install from disk → choose the zip file).
- Drag and drop the model to Blender. Check the "disable bone shape" option.
The UVs will be mirrored. To fix it, go to the "UV Editing" tab, change the pivot to "2D Cursor", select all meshes and go to UV → mirror Y axis.
-Change the name of the UV from `UVMap` to `uv1`.
To import the animation, go to file → import → source engine. Change "up axis" to Y, rotation mode to "quaternion" and click on "Import SMD".
- To scale down the model and make it work correctly in DSTS, download [Smart Apply Scale](https://yakivsan.gumroad.com/l/smart_apply_scale).
Appmon models should be scaled down to around `0.0055`.  
After scaling, select the skeleton, press the `N` key, and use Smart Apply Scale to apply the transformation (disable "create backup copy").  
Then select the mesh and go to `object → apply → all transforms`.

Note: if the UV maps are completely broken after importing the model, check if it has multiple UV channels. The second one is usually fine.

# Fix and optimize animations for DSTS:
**Under construction** 🚧  
Some animations work fine in Blender but not in Time Stranger.
- Select the armature and the animation. Press the `tab` key to enter edit mode (animation track must turn green).
- In the the animation tab, select all bones, go to frame `0` and insert a keyframe (right click in viewport → insert frame).

