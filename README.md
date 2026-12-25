# ClientSort (Unofficial Marrow Port)

![ClientSort sorted chest with inline trigger buttons](docs/cover.webp)

An **unofficial Marrow port** of [TerminalMC/ClientSort](https://github.com/TerminalMC/ClientSort) (`v3.106.0+26.4.1`, commit `e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`), written in Blood for standalone vanilla Minecraft Java Edition `26.4.1`.

This project is not made by, endorsed by, or affiliated with TerminalMC, NotRyken, Siphalor, Roundaround, or Mojang Studios.

## Features

- **Four inventory operations:** Sort, Fill Stacks, Restock (match transfer), and Transfer, triggered by inline `13x13` buttons or keybinds (middle mouse button sorts by default). Works on chests, double chests, barrels, shulker boxes (with non-nesting enforcement), player inventory, furnaces, crafting tables, Creative inventory, and other vanilla or `MarrowScreen` containers.
- **Five sort orders and full tie-breaking:** `Creative` (default, using Minecraft's live component-aware creative search-tab order), `Quantity` (`Shift`), `Alphabet` (`Ctrl`), `Raw ID` (`Alt`), and `None`, plus `startOverrideItems` / `endOverrideItems` and all 5 `StackComparison` stages (count, custom name, vanilla tooltip lines, `DYED_COLOR` HSB, and durability damage).
- **Optional server acceleration:** Enabled by default (`useServerAcceleration`) via a `clientsort:hello_c2s` / `hello_s2c` handshake (protocol `v1`). Runs atomic 2-step `collect` -> `sort`, `stack_fill`, and `transfer` on the server while keeping every `DataComponentPatch` in the JVM, with bounds-first validation, per-player rate limiting, optional `useClientFallback`, and dedicated-server auto-blacklisting on unexpected slot mismatches.
- **Client-side survival and Creative operators:** When server acceleration is off or unavailable, survival containers drain rate-limited clicks per frame (`interactionInterval`, default `10 ms`) with exact `Slot.mayPlace` checks, bundle swap handling, and outside-click throw blocking. The Creative inventory's Survival tab applies atomic snapshot-copied slot updates via `MenuWrite.menu_creative_apply`.
- **Native widget-layer rendering and dark mode:** Inline `13x13` button sprites render inside `HUD_PHASE_CONTAINER_WIDGETS`, so vanilla carried items and hover tooltips always draw cleanly above them and buttons stay visible while `F1` hides the HUD. Includes all 21 light and 21 dark upstream sprites: enable the optional built-in **ClientSort: Dark Mode** pack in `Options -> Resource Packs` (reloads live), or toggle `Dark Mode Buttons` in `/clientsort` -> `Buttons`. Also registers `JEI` HUD exclusion rectangles.
- **Live layout and policy editor:** Right-click any trigger button (or press your `Open Editor` keybind for the selector overlay) to drag or arrow-nudge button offsets (`1 px`, or `6 px` with `Shift`), right-click buttons to toggle visibility (`Shift` + right-click to disable the operation), click slots to ignore/lock them, split policies by class or title, configure auto-operations, or copy the active policy key.
- **Native keybinds and 7-tab options screen:** Registers all 6 bindings in Minecraft's `Options -> Controls -> Key Binds` (`options.txt`) with bidirectional sync to the in-mod `Keybinds` tab and live conflict checks against rebound vanilla pick-item, drop, swap-offhand, and hotbar keys. Open the 7-tab `ConfigScreen` (`General`, `Sorting`, `Matching`, `Sounds`, `Keybinds`, `Buttons`, `Policies`) with `/clientsort` or from a Marrow mod list (`has_config_screen: true`).
- **Client-side interaction sounds:** Optional pitch-ramping `SoundEvent` playback (default `minecraft:block.note_block.xylophone`, `0.50` to `2.00` pitch) on `SOUND_SOURCE_MASTER` during client-side sorting and transfer operations, with real per-voice stop/replace (`Ui.play_client_sound_voice`) when `Allow Overlap` is off.
- **Localization:** Includes `en_us`, `ru_ru`, and `zh_cn` (`631` `MLOC2` entries, including the 3 lowercase `TBL_KEYBIND` aliases per locale).

## Commands

- `/clientsort` (or `/clientsort config`, client): Opens the 7-tab ClientSort options screen. Registered in Brigadier so it highlights cleanly in chat; other subcommands pass through to the server.
- `/clientsort reload` (server, permission level `2+`): Reloads server-side `server.*` configuration from `config/clientsort.bcfg` and sends a confirmation message in chat.

## Compatibility & Known Notes

- **Marrow version:** `v0.0.2` requires Marrow `v0.3.9+` (post-`v0.3.8` snapshot `8fa168a6+`, `SDK_SCHEMA_HASH = 0x945960E9E3034B77`) on standalone vanilla Minecraft `26.4.1`. (`v0.0.1` runs on Marrow `v0.3.8`.)
- **Built-in dark-mode resource pack:** `resourcepacks/clientsort-dark-mode/` is registered as the optional built-in pack **ClientSort: Dark Mode** (`clientsort:clientsort-dark-mode`) in `Options -> Resource Packs` (off by default). Enabling or disabling it reloads both inline container buttons and the `/clientsort` -> `Buttons` preview live without changing `darkModeButtons`.
- **Standalone ecosystem:** Upstream optional Fabric/NeoForge compatibility stubs (`ItemLocksCompat`, `LockedInSlotsCompat`, `StackTncCompat`, EMI `ReloadWorkerMixin`, SuperMartijn642CoreLib `WidgetContainerScreenMixin`) are intentionally omitted. External slot locking maps to Marrow's `MENU_SLOT_FLAG_IGNORED`, and `JEI` overlap is prevented with `Ui.r#region(..., true)`.
- See [`PARITY.md`](PARITY.md) for the full 51-row parity matrix against upstream `v3.106.0+26.4.1`.

## Building & Testing

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o <out>/clientsort.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db>
marrow pack . -o <out>/pack --json
```

## License & Attribution

Licensed under the Apache License 2.0 ([`LICENSE`](LICENSE); verbatim upstream copy in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
Includes preserved third-party notices for **Mouse Wheelie** (`Apache-2.0`, Siphalor) and **Inventory Management** (`MIT`, Evan Steinkerchner / Roundaround) under `assets/clientsort/license/` and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
