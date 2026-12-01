# Changelog

All notable changes to **Textures2K Patcher** are documented in this file.

## - 2026-12-01

### Fixed
- **Giant Dragon's Blood Trees Visual Artifacts (Hyrule Ridge / Seres Scablands):** Automatically skips two corrupted textures from the source 4K pack (`Plant_TreeDragonblood_Bark_C_Alb.txtg` and `Plant_TreeDragonblood_Bark_C_Nrm.txtg`) during conversion via `SKIP_DEFECTIVE_BC1`. This allows the game to fall back cleanly to Nintendo's original textures on those giant trunks while keeping all other 2K textures intact.

### Improved
- **Alpha Channel & Transparency Preservation:** Downscales alpha channels separately (`-sepalpha`) with coverage preservation (`--keep-coverage`) so foliage, moss, and decals stay sharp without transparency loss.

### Migration Note (from v1.0.1)
- Users who already converted their pack on `v1.0.1` do not need to re-run the patcher—simply delete `Plant_TreeDragonblood_Bark_C_Alb.txtg` and `Plant_TreeDragonblood_Bark_C_Nrm.txtg` from your generated `romfs\TexToGo` folder.

### Build Verification
- **Archive:** `Textures2K_Patcher_1.0.3.zip`
- **SHA-256:** `3680b3d3cb2aa5dd0a86a6a27bef522e99f47b649b9bfabe121f2cd27ce0093d`

---

## - 2026-11-30

### Added
- Initial standalone Windows release converting oversized 4K `.txtg` textures down to 2K (`2048px`) while keeping existing 2K textures untouched.
- Automatic VRAM memory limit adjustment presets for **6 GB** and **8 GB** GPUs.
