> [!IMPORTANT]
> Tools and plugins used specifically for **EDENS ZERO** mesh modding.

## 🔧 Required Tools

These are essential for extracting models, editing them in Blender, and preparing them for in-game use.

### 🗃️ Game Asset Extraction

- [**UModel (UE Viewer)**](https://www.gildor.org/en/projects/umodel) — Extracts character models, skeletons, and materials from the game  
- [**UAssetGUI**](https://github.com/iAmAsval/UAssetGUI) — Inspects material paths, folder structure, and metadata  
- [**FModel**](https://github.com/4sval/FModel) — Browses assets, previews models/textures, and views `.uasset` contents in a JSON-style layout  
  > ⚠️ Exporting is currently unreliable

---

### 🎨 Blender & Import Plugins

- [**Blender**](https://www.blender.org/) — Version 3.4 **or higher** recommended

#### Recommended Import Methods

- **glTF Importer** — Built into Blender (✅ Recommended for ease of use)  
- [**Blender 3.x PSK Addon**](https://github.com/Befzz/blender3d_import_psk_psa) — Stable and supports batch import  
- [**Blender 4.x PSK Addon**](https://github.com/DarklightGames/io_scene_psk_psa/) — Less reliable; imports one mesh at a time  
  - Requires renaming armature to `"Armature"` manually after import

---

### 🧪 Unreal Engine & Packaging

- [**Unreal Engine 4.27.2**](https://www.unrealengine.com/en-US/download) — Required for proper mesh mod cooking  
- [**UnrealPak Tool**](https://github.com/RiotOreO/unrealpak) — Packages your mod as a `.pak` file for installation

---

## 🖼️ Optional Image Editing Tools

Useful for editing UI assets, icons, or preview images.

- [**GIMP**](https://www.gimp.org/) — Free, open-source image editor  
- [**Photoshop**](https://www.adobe.com/products/photoshop.html) — Paid industry standard  
- [**Paint.NET**](https://www.getpaint.net/) — Lightweight and supports `.TGA` with plugins

📌 **EDENS ZERO texture workflow uses `.TGA` format**, not `.DDS`.

---

> 💡 Need a walkthrough? Start with the [Model Modding Guide](Models).
