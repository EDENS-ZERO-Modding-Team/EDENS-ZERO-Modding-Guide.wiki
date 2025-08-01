# Modding Eden's Zero Meshes

*A complete guide to mesh-only modding (reusing in-game textures and materials)*

*Last updated: July 31, 2025*

---

## Overview

In this guide you will learn the basic workflow of modding Eden's Zero meshes from Extraction to repacking and everything between. It assumes basic familiarity with Blender, but no prior knowledge of UModel, UAssetGUI, or Unreal Engine is required. The following sections will be covered:
- [Exporting from UModel](#exporting-from-umodel)
- [Blender - Importing](#blender-import--gltf-workflow-recommended)
- [Blender - Fixing/working with Outline Meshes](#fixing-outline-meshes)
- [Blender - Material Assignments](#check-material-assignments)
- [Blender - Exporting (for UE4)](#exporting-fbx-from-blender)
- [Unreal Engine 4](#unreal-engine-setup-ue-427-only)
- [Packaging into a mod](#packing-with-unrealpak)

### Required Tools

- [UModel (UE Viewer)](https://www.gildor.org/en/projects/umodel) — to extract game models
- [Blender](https://www.blender.org/) (Version 3.4 **or higher** recommended)
- **Blender glTF importer**
- [Blender 3.x PSK Addon](https://github.com/Befzz/blender3d_import_psk_psa)
- [Blender 4.x PSK Addon](https://github.com/DarklightGames/io_scene_psk_psa/) (not as reliable as 3.x)
  - Only imports 1 psk at a time
  - Must rename armature from mesh name to "Armature"
- [UAssetGUI](https://github.com/iAmAsval/UAssetGUI) — to inspect original asset metadata
- [Unreal Engine 4.27.2](<https://www.unrealengine.com/en-US/download>) — must use this version
- [UnrealPak Tool](https://github.com/RiotOreO/unrealpak) — for packing the final mod

---

## Exporting from UModel
1. Launch UModel and browse to your games install location and Paks folder.
   - Note: Any mods present in paks will be loaded, remove these before using Umodel
2. Use the following settings when prompted:
   - **Game**: Unreal Engine 4
   - **Version**: 4.27 
<img width="493" height="372" alt="image" src="https://github.com/user-attachments/assets/634f2107-bf44-4268-821b-e14da5c2def5" />

> This game does not have AES key, the files are open to be modded with no encryption

3. Navigate to a character mesh, pictured below is an example exporting Rebecca's entire folder all at once. This makes it easer for future modding:
   ```
   EDENSZERO/Content/Assets/Characters/Players/pc02
   ```
![Umodel](https://github.com/user-attachments/assets/f3ab0d9c-4290-4dcf-9d79-29d45fbaab4d)


4. Right click the desired character folder
- Select 'Save folder packages' — Saves the raw Uassets which can be opened in UAssetGUI to view pathing information.
- Select 'Export folder content' — Exports models to `.psk`/`.gltf` format and their textures to `.tga`
  - You will be prompted to choose a Skeletal Mesh format:
    - `.gltf` — Modern open format with better Blender compatibility
    - `.psk` — ActorX mesh format
	
---

## Choosing .psk vs .gltf

| Format  | Pros                                                               | Cons                                                                                 |
| ------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `.gltf` | Correct mesh scale                                                 | Armature appears incorrectly (bones rotated/smaller)                                 |
| `.psk`  | Clean armature display in Blender                                  | Requires manual scale fix on import; may import broken or partial outline meshes     |


> Note: Weight painting and animation compatibility are equivalent for both formats.

📌 In this guide, **the skeleton is only needed as a placeholder** to match Unreal’s expected structure. It will be discarded later.

---

## Blender Import – .gltf Workflow (Recommended) 

Import the `.gltf` file directly via `File > Import > glTF 2.0`.

- No mesh scale change required — model appears correctly sized.
- Materials and outline meshes are automatically included.

---

## Blender Import – .psk Workflow

1. Install the corresponding `import psk` plugin for your preferred Blender version.
2. Import with the following settings:
   - **Bone Length**: `3m`
   - **Scale**: `0.01`

![blender set](https://github.com/user-attachments/assets/e827b7dd-5c9a-4487-abc2-a59810ff166b)


## Fixing Outline Meshes

Many characters use a duplicated mesh with a special material to simulate black character outlines.

- `.gltf` often includes these materials automatically.
- `.psk` may import broken outlines — delete and rebuild.

### Best Practice

- Delete all outline meshes at the start (only delete working outlines if you plan on making mesh edits)
  - While in edit mode, go to the materials tab in blender and select any MI with "Outline" in the name
  - Click on "Select", this will select all vertices that are assigned to that outline material
  - Delete this mesh entirely (especially if you used `.psk` format)

![blender ex 2](https://github.com/user-attachments/assets/c1017082-924d-44c1-b489-2eeb590b9692)


  - Work only with the base mesh (Make your mod)
  - After modeling, duplicate the base mesh and re-assign the outline material ( Shift + D to duplicate, then right click to deselect)
     - Don't make the duplicate a separate object, you want the duplicate mesh to be joined with the original

---

## Check Material Assignments

1. Open the original mesh `.uasset` in UAssetGUI
2. Under **Import Data**, find the material slots
<img width="1089" height="372" alt="image" src="https://github.com/user-attachments/assets/ab4c26d9-90dd-46dd-94b9-abcc24aa6f4a" />

3. In Blender:
   - Match material slot names
   - Assign materials to correct faces

![Blender ex 4](https://github.com/user-attachments/assets/90c86a78-5be1-4922-9218-6affd4b2d2a7)

> Incorrect slot names/order can break materials in-game. In this example I checked that each material had the correct assigned mesh. There should be two outline materials and two clothing materials for this example.



---

## Exporting FBX from Blender

Export your mesh using these settings:
> ⚠️ Make sure both the mesh and armature are selected in the viewport
- ✅ Enable **Include > Selected Objects**
  - Make sure your armature and mesh are selected
- **Geometry > Smoothing**: `Face`
- ✅ Enable **Geometry > Tangent Space**
- ✅ Enable **Armature > Only Deform Bones**
- ❌ Disable **Armature > Add Leaf Bones**

---

## Unreal Engine Setup (UE 4.27 Only)

You must use **UE 4.27** — other versions will break compatibility.

### Project Setup

1. Create a new **Blank** project
2. Name it and select "Create Project"

![UE4 settings](https://github.com/user-attachments/assets/160e17bf-0d26-4b72-96fa-f2b8235420d6)

### Folder Structure

1. Recreate the folder structure in the Content Browser window at the bottom 
   - Right click in the empty area of the browser and add new folders
   - Add the correct folder paths for MI's, Skeletal Mesh, and the Skeleton
<img width="493" height="422" alt="image" src="https://github.com/user-attachments/assets/48491bdc-3546-44c6-87b3-6a4fe215ec27" />

  - In this example I recreated the following paths according to UAssetGUI
    - Outline skin — `/Game/Assets/Characters/Materials/Outline/Players/pc02/MI_pc02_Outline_M_Skin`
    - Outline waist — `/Game/Assets/Characters/Materials/Outline/Players/pc02/MI_pc02_Outline_M`
    - Skin material — `/Game/Assets/Characters/Players/pc02/pc02df_001/color_01/MI_pc02_000_Skin`
    - Waist (clothing) material — `/Game/Assets/Characters/Players/pc02/pc02_015/color_01/MI_pc02_015_waist`
    - Skeletal mesh (the folder the Uasset was in originally) — `/Game/Assets/Characters/Players/pc02/pc02_015/pc02_015_5`
    - Base skeleton — `/Game/Assets/Characters/Players/pc00/pc00_base/pc00_base_Skeleton`
> At the time of writing this it does seem that every player character shares the same base skeleton: `pc00_base_Skeleton`

### Importing FBX

1. Import your FBX into the same folder as the original Uasset
   - TIP: you can just drag and drop files into the content browser
2. Use default import settings except choose:
   - ✅ Enable **Preserve Smoothing Groups**
   - **Import Normals and Tangents** (NOT "Generate")
3. Move generated assets; Skeletal Mesh, Skeleton, and Material Instances (MI's) into proper folders as seen in UAssetGUI
4. Delete auto-generated PhysicsAsset

![UE4 mats ex](https://github.com/user-attachments/assets/7b26b89e-6d7c-4298-a26a-bf54725b8eaf)

### Final Checks

1. Open Skeletal Mesh asset
2. Verify:
   - Material slots match original names exactly
   - Skeleton is assigned and named correctly
   - Correct paths
      - Hover mouse cursor over each name and it will show the folder path

![UE4 mats check](https://github.com/user-attachments/assets/a6bf62b2-31c4-4db9-abb4-a256e178c0db)

3. ``Save All`` changes in content browser
---

## Cooking & Cleanup

1. In UE: `File > Cook Content for Windows`
2. In your unreal project folder go to:
   ```
   Saved/Cooked/WindowsNoEditor/YourProject/Content/...
   ```

### What to Delete

- ❌ `Skeleton.uasset`
- ❌ all `Material.uasset` and their corresponding `.uexp` files

> These files were only needed to satisfy UE internal paths for the skeletal mesh. Leaving them in will cause broken materials or skeleton mismatches in-game.

### What to Keep

- ✅ `SkeletalMesh.uasset`
- ✅ `SkeletalMesh.uexp`

<img width="503" height="309" alt="image" src="https://github.com/user-attachments/assets/006fe3c3-226e-48d6-b412-454ea698b60f" />

> The only two files being kept. Does not matter if empty folders are left over from before

---

## Packing with UnrealPak

> This makes your mesh mod usable by the game. In this example I am using the version that comes with a `.bat` for "drag n' drop" convenience.

1. Create a folder with the following naming convention: `zzNamedMod_P`  
   - the first letter `zz` ensures the mod is loaded after the main games `.pak`
   - `_P` means it is a "patch" to the game
2. In that folder create another folder: `EDENSZERO`
3. In you unreal project folder go to:
   ```
   Saved/Cooked/WindowsNoEditor/YourProject/Content
   ```
4. Copy the `Content` folder into the `EDENSZERO` folder from step 2
5. Drag and drop `zNamedMod_P` folder on top of `UnrealPak-With-Compression.bat`

![folders](https://github.com/user-attachments/assets/83ea2db1-36b8-404b-813f-ab4f678f0c52)

6. A `.pak` file will be generated — Place in the games `Paks` folder:

```
steamapps\common\EDENS ZERO\EDENSZERO\Content\Paks
```
