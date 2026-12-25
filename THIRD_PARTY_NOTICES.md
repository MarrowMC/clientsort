# Third-Party Notices and Provenance

This repository is an **unofficial Marrow port** of **ClientSort** written in
Blood for standalone vanilla Minecraft Java Edition `26.4.1`. It is not made by,
endorsed by, or affiliated with TerminalMC, NotRyken, Siphalor, Roundaround, or
Mojang Studios.

## Upstream Project: ClientSort

- **Repository:** https://github.com/TerminalMC/ClientSort
- **Branch / Tag:** `mc26.4` (`v3.106.0+26.4.1-fabric` / `v3.106.0+26.4.1-neoforge`)
- **Pinned Commit SHA:** `e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`
- **Mod Version:** `3.106.0`
- **Owner / Author:** TerminalMC / NotRyken
- **Contributors (per upstream `gradle.properties`):** Siphalor (Mouse Wheelie), Roundaround (Inventory Management), TauCu (#49, #81), octoturt (#14)
- **Translators (per upstream `gradle.properties`):** Xinyang-Gao (`zh_cn`), rfin0 (`ru_ru`)
- **License:** Apache License 2.0 (`Apache-2.0`)
- **Root License Blob SHA:** `d645695673349e3947e8e5ae42332d0ac3164cd7` (`LICENSE.txt`, copied verbatim to `LICENSE-UPSTREAM` and `LICENSE`)
- **Copyright:** `Copyright 2026 TerminalMC`

### Copied Upstream Static Assets

All static assets below were audited at commit `e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`.
Upstream contains zero `.ogg` sound files and zero bundled fonts. All 104 upstream
Java source files carry Apache-2.0 headers (79 TerminalMC, 18 Siphalor + TerminalMC,
7 Roundaround + TerminalMC). No upstream Java code, Gradle scripts, or binaries
were executed or copied; all `.blood` code is a clean-room Marrow implementation.

- `assets/clientsort/icon.png` (512x512, `Apache-2.0`)
- `assets/clientsort/lang/en_us.json` (206 keys, `Apache-2.0`)
- `assets/clientsort/lang/ru_ru.json` (209 keys, `Apache-2.0`, translator: rfin0)
- `assets/clientsort/lang/zh_cn.json` (207 keys, `Apache-2.0`, translator: Xinyang-Gao)
- `assets/clientsort/textures/gui/sprites/widget/*.png` (21 sprites, 13x13, light mode, `Apache-2.0` / `MIT` per Inventory Management notice below)
- `assets/clientsort/textures/gui/sprites/widget_dark/*.png` (21 sprites, 13x13, copied from upstream `common/src/main/resources/resourcepacks/clientsort-dark-mode/assets/clientsort/textures/gui/sprites/widget/*.png` for direct `Ui.sprite` dark-mode selection)
- `resourcepacks/clientsort-dark-mode/` (verbatim copy of upstream built-in optional dark-mode resource pack: `pack.mcmeta`, `pack.png`, and 21 13x13 sprites)
- `assets/clientsort/license/**` (all 4 nested license/header files preserved verbatim)

### Exclusions

- Upstream `assets/images/*.png` and `*.gif` (README marketing media) were excluded.
- Upstream `gradlew`, `gradlew.bat`, `gradle/`, `buildSrc/`, and `.github/workflows/` were excluded.
- No non-permissive assets were found.

## Nested Third-Party License Notices (Preserved Verbatim)

All four files from upstream `common/src/main/resources/assets/clientsort/license/`
are preserved verbatim under `assets/clientsort/license/`:

| Path | Git Blob SHA | License |
|---|---|---|
| `assets/clientsort/license/HEADER.txt` | `aa84df621b9f734553f411fd4ead6e3db5426a08` | `Apache-2.0` |
| `assets/clientsort/license/inventory-management/HEADER.txt` | `ee9d21081ba254980b74ca76b632c9ccf7788537` | `Apache-2.0` |
| `assets/clientsort/license/inventory-management/LICENSE.txt` | `e66a8a9938d50b83727bf719017793045dde975b` | `MIT` |
| `assets/clientsort/license/mouse-wheelie/HEADER.txt` | `b4078128366c13db95431cea7a2f82fa604ff706` | `Apache-2.0` |

### 1. Mouse Wheelie (`Apache-2.0`)

- **Project:** https://github.com/Siphalor/mouse-wheelie
- **Author:** Siphalor
- **Copyright:** `Copyright 2022 Siphalor`
- **License:** Apache License 2.0 (see `LICENSE-UPSTREAM` and `assets/clientsort/license/mouse-wheelie/HEADER.txt`)
- **Upstream scope:** Item comparison, client and server-side sorting, client-side interaction manager.

### 2. Inventory Management (`MIT`)

- **Project:** https://github.com/Roundaround/mc-fabric-inventory-management
- **Author:** Evan Steinkerchner (Roundaround)
- **License:** MIT (preserved verbatim in `assets/clientsort/license/inventory-management/LICENSE.txt` and below)
- **Upstream scope:** Inventory trigger buttons, button generation, button position editor.

```text
Copyright (c) 2021 Evan Steinkerchner (Roundaround).

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
