# Technical Post-Mortem: Giant Dragon's Blood Trees Visual Artifacts (v1.0.3)

## 1. Context & Goal
- **Tool:** Textures2K Patcher (built for `totk-pc-recomp`, also compatible with emulators using standard `romfs/TexToGo` structure).
- **Objective:** Downscale the community 4K texture pack (HDPacks, ~10,400+ `.txtg` files, of which ~511 exceed 2048px) to a maximum resolution of **2K (2048px)** and adjust VRAM heap limits so intermediate 6 GB and 8 GB GPUs (e.g., GTX 1660 Super, RTX 2060, RTX 3050, RX 5600 XT) can run the game at a stable 60 FPS without VRAM overflows or stutters.

---

## 2. The Visual Issue
- **Symptom:** When running the converted texture pack from `v1.0.1`, solid, opaque dark rectangular blocks appeared on the trunks of Giant Dragon's Blood Trees in **Hyrule Ridge / Seres Scablands** (Thundra Plateau).
- **Initial Isolation:** Disabling the texture mod in the `totk-pc-recomp` menu immediately restored clean tree trunks, confirming the artifact originated from specific files inside `romfs\TexToGo`.

---

## 3. Investigation & Systematic Elimination

### Phase A — Alpha Channel & Transparency Preservation (v1.0.2 Base)
- **Hypothesis:** Downscaling BC1 textures with 1-bit alpha and decals was losing alpha information, turning transparent regions into solid black.
- **Pipeline Fix:** Updated `texconv` parameters to downscale alpha channels separately (`-sepalpha`) with coverage preservation (`--keep-coverage`), protecting foliage, moss, and decals against transparency loss.

### Phase B — False Positives in Generic Alpha Scans
- **Automated Scan:** A heuristic scan searched for BC1 files mixing transparent pixels (`alpha == 0`) with dark opaque pixels (`RGB < 45`), flagging 4 generic files (`Mushroom`, `Crack`, `Moss`, and `CmnTex_Plant_*Moss*` / `CmnTex_Decal_*`).
- **In-Game Verification:** Removing these files did not fix the dark rectangles on the Giant Dragon's Blood Trees, proving they were false positives. All 4 files were restored to the pack.

### Phase C — Pixel Inspection & Direct Isolation of Dragonblood Assets
- Six textures with the `Plant_TreeDragonblood_*` prefix were identified in `TexToGo`:
  1. `Plant_TreeDragonblood_Bark_C_Alb.txtg` (Giant tree trunk Albedo/color)
  2. `Plant_TreeDragonblood_Bark_C_Nrm.txtg` (Giant tree trunk Normal map)
  3. `Plant_TreeDragonblood_Bark_D_Alb.txtg` (Medium tree trunk Albedo)
  4. `Plant_TreeDragonblood_Bark_D_Nrm.txtg` (Medium tree trunk Normal map)
  5. `Plant_TreeDragonblood_Root_D_Alb.txtg` (Roots Albedo)
  6. `Plant_TreeDragonblood_Root_D_Nrm.txtg` (Roots Normal map)
- **Why Static Pixel Analysis Failed:** Automated inspection flagged `Plant_TreeDragonblood_Bark_C_Alb.txtg` as `100% opaque (alpha = 255)` with no alpha defects, initially suggesting only the `_Nrm` map was corrupted. In reality, the dark rectangular artifact had already been baked into the RGB channels of the source 4K Albedo file by HDPacks.
- **3-Step In-Game Cross-Elimination (Seres Scablands):**
  1. **Test 1 — Remove all 6 Dragonblood files:** The dark rectangular artifacts disappeared 100%, confirming the root cause was isolated to this asset group and originated in the base 4K pack.
  2. **Test 2 — Restore 5 files, excluding only `Plant_TreeDragonblood_Bark_C_Nrm.txtg`:** The dark rectangles returned (appearing slightly semi-transparent due to mixing the mod's corrupted Albedo with Nintendo's clean Normal map), proving `Plant_TreeDragonblood_Bark_C_Alb.txtg` also contained the baked-in artifact.
  3. **Test 3 — Exclude only the giant trunk pair (`Bark_C_Alb` + `Bark_C_Nrm`), keeping `Bark_D` and `Root_D` active:** Giant tree trunks rendered 100% clean while preserving 2K textures on medium trees and roots.

---

## 4. Final Implementation (v1.0.3)

### Automatic Exclusion (`src/patcher.py`)
Added both corrupted source textures to `SKIP_DEFECTIVE_BC1` (matched case-insensitively during conversion):

```python
SKIP_DEFECTIVE_BC1 = frozenset({
    "plant_treedragonblood_bark_c_alb.txtg",
    "plant_treedragonblood_bark_c_nrm.txtg",
})
```

Omitting these two files allows `totk-pc-recomp` to fall back cleanly to Nintendo's original textures specifically on Giant Dragon's Blood Tree trunks while keeping all remaining 2K textures active.

### Migration for Existing `v1.0.1` Users
Users who already converted their pack do not need to re-run the patcher—simply delete `Plant_TreeDragonblood_Bark_C_Alb.txtg` and `Plant_TreeDragonblood_Bark_C_Nrm.txtg` from `romfs\TexToGo`.

### Build Verification
- **Release Archive:** `Textures2K_Patcher_1.0.3.zip` (21 files, ~83.7 MB uncompressed / ~38.2 MB compressed)
- **SHA-256:** `3680b3d3cb2aa5dd0a86a6a27bef522e99f47b649b9bfabe121f2cd27ce0093d`
