# ClientSort (Unofficial Marrow Port)

An **unofficial Marrow port** of [TerminalMC/ClientSort](https://github.com/TerminalMC/ClientSort) (`v3.106.0+26.4.1`, commit `e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`), written in Blood for standalone vanilla Minecraft Java Edition `26.4.1`.

This project is not made by, endorsed by, or affiliated with TerminalMC, NotRyken, Siphalor, Roundaround, or Mojang Studios.

## Current Status

**Pre-release / `BLOCKED_ON_CORE` (no `v0.0.1` tag yet).**

Built and verified against `marrow 0.3.6` (`37aa786a`, including Pillar A container-screen introspection and `HOOK_SCREEN_MOUSE`):
- All 5 sort orders (`none`, `alphabet`, `creative`, `quantity`, `rawId`), start/end item overrides, and all 5 `StackComparison` tie-breakers (count, custom name, tooltip lines, dye HSB, damage) in zero-allocation Blood (`order.blood`).
- All 4 operations (`Sort`, `Fill Stacks`, `Restock`, `Transfer`) for survival click planning (including 5-click same-item full/partial swaps, bundle RMB swaps, and shulker-nesting guards), creative planning, and server-mapping generation, plus rate-limited `InteractionQueue`, `SoundTracker`, `AutoOpScheduler`, and vanilla keybind conflict checks (`engine.blood`).
- Full `ClassPolicy` and `ServerClassPolicy` data-string codecs, 11 client and 4 server defaults, 21 legacy `class_*` upgrades, and `PolicyManager` resolution (`policy.blood`).
- Full client and server configuration persisted in `config/clientsort.bcfg`, plus `RawIdCache` (`Data.registry_ids("minecraft:item")`, 1686 items verified live) and `OverrideCache` (`Data.tag_has`) (`config.blood`).
- All 8 upstream binary C2S/S2C payload codecs plus `hello_c2s`/`hello_s2c`, strict fail-closed decoding, per-player rate limiting, and atomic server-side validation/execution (`net_proto.blood`).
- Inline 13x13 trigger-button layout and renderer (all 21 light and 21 dark upstream sprites), `SelectorScreen`, `EditorScreen` (14 controls, drag/arrow nudge, RMB/Shift+RMB toggles, slot ignoring, split-on-class/title, confirm modals, clipboard copy), debug overlay, and warning overlay (`buttons.blood`).
- Native 7-tab `kit_vanilla` `ConfigScreen` (`General`, `Sorting`, `Matching`, `Sounds`, `Keybinds`, `Buttons`, `Policies`) opened with `/clientsort`, plus `/clientsort reload` server command (`perm_level >= 2`).

Live inline trigger buttons, `SelectorScreen`, `EditorScreen`, and survival `Sort`/`Fill Stacks`/`Restock`/`Transfer` are wired directly to Marrow Pillar A (`Ui.menu_screen_info`, `Ui.menu_slot_meta`, `Ui.menu_title`, `HOOK_SCREEN_MOUSE`, `MenuWrite.menu_click`) with zero hardcoded slot pixel tables. Creative search-tab ordering, tooltip/dye sort metadata, exact container-group/`mayPlace`/screen-class metadata, server-side `AbstractContainerMenu` mutation, client UI sound playback, and native `TBL_KEYBIND` registration remain gated awaiting Marrow core primitives (`GAP-CS-1..10`). See [`PARITY.md`](PARITY.md) for the full matrix.

## Commands

- `/clientsort` (client): Opens the 7-tab ClientSort options screen. Other arguments fall through to the server.
- `/clientsort reload` (server, permission level 2+): Reloads server-side `server.*` configuration from `config/clientsort.bcfg`.

## Testing & Building

```powershell
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o <out>/clientsort.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db> --no-export-content
marrow pack . -o <out>/pack --json
```

## License & Attribution

Licensed under the Apache License 2.0 (`LICENSE`, upstream verbatim copy in `LICENSE-UPSTREAM`).
Includes preserved third-party notices for **Mouse Wheelie** (`Apache-2.0`, Siphalor) and **Inventory Management** (`MIT`, Evan Steinkerchner / Roundaround) under `assets/clientsort/license/` and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
