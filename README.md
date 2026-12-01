# Textures2K Patcher (`totk-pc-recomp`)

**Textures2K Patcher** is a lightweight standalone tool that converts the *Tears of the Kingdom 4K Texture Pack* (by HDPacks) into an optimized **2K** version for **`totk-pc-recomp`**.

While ~95% of the original pack's 10,400+ textures are already 2K, the remaining **~511 4K textures** and high memory heap limits cause severe VRAM overflows, stuttering, and host memory spills on **6 GB and 8 GB GPUs** (such as GTX 1660 Super, RTX 2060, RTX 3060 8GB, and RX 6600).

## Key Features
* **Targeted 4K → 2K Downscaling:** Automatically detects and downscales only the oversized 4K textures while preserving mipmaps and BC compression formats.
* **Custom VRAM HeapDef Profiles:** Rebuilds `Product.Nin_NX_NVN.HeapDef.byml.zs` to cap texture heap allocations safely within 6 GB / 8 GB VRAM budgets.
* **Zero Setup Required:** Bundles Portable Python, `texconv`, and `txtg-cli` — just extract and double-click `run.bat`.
* **Resume Support:** Safely resumes interrupted conversions without reprocessing completed files.

## Download & Usage
1. Download the latest standalone `.zip` package from the **[Releases](../../releases)** tab on the right.
2. Extract the archive anywhere on your PC.
3. Run `run.bat` and point it to your extracted HDPacks 4K mod folder (or drag-and-drop the folder onto the script).
4. Copy the generated 2K mod folder into your `totk-pc-recomp/mods/` directory.

> **Steam Deck / Linux Users:** Run the patcher on a Windows PC to generate the 2K mod folder, then copy the output folder directly to your Steam Deck's `mods/` directory.
