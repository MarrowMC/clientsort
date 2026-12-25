# Changelog

All notable changes to this unofficial Marrow port of ClientSort are recorded here.

## 2026-12-26 v0.0.2

### Highlights

- **Built-In Dark Mode Resource Pack**: Enable **ClientSort: Dark Mode** directly from `Options -> Resource Packs` (listed under `Available` by default, optional). Both inline container buttons and the `/clientsort` -> `Buttons` preview reload to dark-mode sprites immediately while `Dark Mode Buttons` stays `OFF`, and revert cleanly to light sprites when you disable the pack. ([#2](https://github.com/MarrowMC/clientsort/pull/2))
- **True Non-Overlapping Sort Sounds**: Turn `Allow Overlap` off in `/clientsort` -> `Sounds` to stop and replace the previous interaction sound on every new note instead of dropping notes inside a `120 ms` cooldown. Rapid client-side sorts stay crisp at full cadence without stacking xylophone tails. ([#2](https://github.com/MarrowMC/clientsort/pull/2))

### UI & Resource Packs

#### Improvements

- Added the `"marrow"` metadata block (`"title": "ClientSort: Dark Mode"`, `"activation": "optional"`) to `resourcepacks/clientsort-dark-mode/pack.mcmeta`, packing all 23 built-in pack files under `marrow_packs/clientsort/clientsort-dark-mode/` (73 total assets) and closing `GAP-CS-9.1` with live `Ui.sprite` reload invalidation on enable and disable. ([#2](https://github.com/MarrowMC/clientsort/pull/2))
- Bumped `marrow.blood` to `version: "0.0.2"` and `sdk: "^0.3.8"` (requires Marrow `v0.3.9+` / `8fa168a6+`, `SDK_SCHEMA_HASH = 0x945960E9E3034B77`). ([#2](https://github.com/MarrowMC/clientsort/pull/2))

### Audio

#### Improvements

- Updated `emit_sound_cue` in `live_menu.blood` to call `Ui.play_client_sound_voice` with `SOUND_VOICE_ID` and `CLIENT_VOICE_UI_2D` (`wire.SOUND_UI_2D`) on `SOUND_SOURCE_MASTER` when `allowSoundOverlap` is `false`, while keeping `Ui.play_client_sound` for overlapping one-shots when `allowSoundOverlap` is `true`. ([#2](https://github.com/MarrowMC/clientsort/pull/2))

#### Bug fixes

- Removed the `SOUND_NO_OVERLAP_MIN_MS` (`120 ms`) spacing approximation and `LiveState.last_sound_ms` from `lib.blood`, matching upstream `SoundManager` stop-before-play behavior on rapid sorts. ([#2](https://github.com/MarrowMC/clientsort/pull/2))

**Full Changelog**: https://github.com/MarrowMC/clientsort/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Sort, Fill Stacks, Restock, and Transfer**: Organize chests, double chests, barrels, shulker boxes, player inventories, and the Creative inventory using inline `13x13` buttons or keybinds (middle-click sorts by default). Hold `Shift` for Quantity, `Ctrl` for Alphabet, or `Alt` for Raw ID, or click normally for Minecraft's live Creative search-tab order. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- **Instant Server Acceleration and Safe Client Mode**: Keep `Use Server Acceleration` on for atomic server-side 2-step `collect` -> `sort`, `stack_fill`, and `transfer` that preserve every item component, or turn it off for per-frame client-side sorting with optional pitch-ramping xylophone sounds and `MenuWrite.menu_creative_apply` on the Creative inventory. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- **Clean Tooltip Layering and Dark Mode Buttons**: Inline trigger buttons render inside `HUD_PHASE_CONTAINER_WIDGETS`, so vanilla tooltips and carried items always draw above them and buttons stay visible while `F1` hides the HUD. Switch between all 21 light and 21 dark upstream sprites in `/clientsort` -> `Buttons`. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- **Live Layout Editor and Slot Locking**: Right-click any trigger button (or press your `Open Editor` keybind) to drag or arrow-nudge button offsets, toggle per-operation visibility, lock ignored slots with a red `X`, split policies by class or title, and save directly to `config/clientsort.bcfg`. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- **Native Key Binds and Brigadier Commands**: Rebind all 6 ClientSort keybinds in Minecraft's `Options -> Controls -> Key Binds` (`options.txt`) or inside the 7-tab `/clientsort` screen, with live conflict checks against rebound vanilla keys. Run `/clientsort` (highlighted cleanly in chat) to configure, or `/clientsort reload` (permission level `2+`) to reload server settings with chat feedback. ([#1](https://github.com/MarrowMC/clientsort/pull/1))

### Inventory Operations & Sorting

#### Improvements

- Added zero-allocation sorting, scoping, and click planning for `Sort`, `Fill Stacks`, `Restock`, and `Transfer`, including 5-click same-item full/partial swaps, bundle swap button handling, 2-slot follow-up queuing, and outside-click throw blocking in `order.blood` and `engine.blood`. ([`309913d`](https://github.com/MarrowMC/clientsort/commit/309913d18e388db5bb50f4588e30295fb387b42e))
- Wired `Ui.menu_slot_meta_ex`, `Ui.menu_slot_may_place`, `Ui.menu_screen_text`, and `MENU_SCREEN_FLAG_INVENTORY_SCREEN` in `live_menu.blood` for exact `slot.container` identity grouping, `ContainerSingleItem` exclusion, bare slot capacity, superclass-chain policy lookup, localized player-inventory titles, and pairwise placement checks (including shulker-box non-nesting). ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- Wired `Ui.menu_item_creative_order` for live component-aware `Creative` sorting, `Ui.menu_item_meta` plus `Ui.item_tooltip_lines` for formatted tooltip tie-breaking (such as enchantments), `DYED_COLOR` HSB tie-breaking, and `Data.tag_ids` expansion for bare `typeMatchTags` paths across all item tag namespaces. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- Wired `MenuWrite.menu_creative_apply` for atomic Creative inventory sorting with unwrapped `SlotWrapper` targets, and added per-frame `InteractionQueue` draining in `on_hud_phase` and `on_hud_2d` for sub-tick `interactionInterval` pacing without requesting `.Render`. ([#1](https://github.com/MarrowMC/clientsort/pull/1))

#### Bug fixes

- Fixed `SortOrder.Quantity` to preserve strict weak ordering via iterative bottom-up stable merge sort, and made `StackComparison` dye checks symmetric (`da && db`). ([`309913d`](https://github.com/MarrowMC/clientsort/commit/309913d18e388db5bb50f4588e30295fb387b42e))
- Fixed `plan_creative_sort` to record pre-collect slot emptiness before merging partial stacks and supply a valid in-range `src_inv_slot` when clearing drained slots, and checked `MENU_SLOT_EX_MAY_PLACE_GENERIC` directly without gating on `SlotWidget.isActive()` so `CreativeModeInventoryScreen$SlotWrapper` slots remain operable. ([#1](https://github.com/MarrowMC/clientsort/pull/1))

### Server Acceleration & Networking

#### Improvements

- Added bounded binary codecs for all 8 upstream C2S/S2C payloads plus the `clientsort:hello_c2s` / `clientsort:hello_s2c` handshake (protocol `v1`), per-player rate limiting, and `ClientNetState` with 20-tick collect timeout and `useClientFallback` in `net_proto.blood`. ([`309913d`](https://github.com/MarrowMC/clientsort/commit/309913d18e388db5bb50f4588e30295fb387b42e))
- Added `server_menu.blood` backed by `WorldRead.player_menu_info`, `player_menu_text`, `player_menu_slots`, and `WorldWrite.player_menu_permute` / `player_menu_move`, advertising `accel_ready: true`, syncing post-collect `state_id` before sending `sort_c2s`, and auto-blacklisting non-player containers on dedicated-server `MENU_OP_ERR_MISMATCH` when `validationActiveServer` is enabled. ([#1](https://github.com/MarrowMC/clientsort/pull/1))

#### Bug fixes

- Validated sender liveness, non-spectator mode, exact non-negative `container_id` (rejecting `-1` wildcards), slot bounds, duplicates, forbidden result/fake slots, single-container bijections, and disjoint `src`/`dst` arrays before policy lookup, closing upstream pre-validation bounds and overlap gaps. ([#1](https://github.com/MarrowMC/clientsort/pull/1))

### UI, Editor, Keybinds, Commands & Audio

#### Improvements

- Added inline `13x13` trigger buttons (all 21 light and 21 dark upstream sprites), `SelectorScreen`, `EditorScreen` (14 rail controls, drag and arrow nudging, slot-ignore `X`, split on class/title, confirm modals, clipboard copy), debug/warning overlays, and the 7-tab `kit_vanilla` `ConfigScreen` with `JEI` HUD exclusion rects. ([`309913d`](https://github.com/MarrowMC/clientsort/commit/309913d18e388db5bb50f4588e30295fb387b42e))
- Split trigger-button sprite rendering into `HOOK_HUD_PHASE` (`HUD_PHASE_CONTAINER_WIDGETS`) while keeping semantic button nodes, `JEI` exclusion rects, button tooltips, and modal overlays in `HOOK_HUD_2D`, and added `HOOK_SCREEN_LIFECYCLE` (`SCREEN_EVENT_OPEN_CONFIG`) with `has_config_screen: true` and `MCAT` metadata. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- Added `content.blood` registering all 6 `TBL_KEYBIND` entries in `Options.keyMappings` (seeding `key.clientsort.op.sort` to middle mouse button on first run), bidirectional sync via `Input.keybinds` and `InputWrite.keybind_set`/`keybind_save`, `Input.raw_event` handling, and live conflict checks against rebound vanilla keys. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- Added declarative Brigadier `commands` metadata for `/clientsort`, `/clientsort config`, and `/clientsort reload` (`perm_level: 2`), and wired `WorldWrite.send_player_message` for `/clientsort reload` chat feedback and permission-denied replies. ([#1](https://github.com/MarrowMC/clientsort/pull/1))
- Wired pitch-ramping client-side interaction sounds through `Ui.play_client_sound` on `SOUND_SOURCE_MASTER` (with a `120 ms` minimum spacing gate when `allowSoundOverlap` is `false`), and added lowercase `TBL_KEYBIND` translation aliases to `en_us`, `ru_ru`, and `zh_cn` (`631` `MLOC2` entries total). ([#1](https://github.com/MarrowMC/clientsort/pull/1))

#### Bug fixes

- Keyed `EditorScreen` policy saves and splits by `Operation` rather than button display index so reordered button layouts never swap policies. ([`309913d`](https://github.com/MarrowMC/clientsort/commit/309913d18e388db5bb50f4588e30295fb387b42e))
- Suppressed redundant `on_config_reload` debug log lines when the loaded configuration is unchanged. ([#1](https://github.com/MarrowMC/clientsort/pull/1))

**Note:** Unofficial Marrow port of [TerminalMC/ClientSort](https://github.com/TerminalMC/ClientSort) `v3.106.0+26.4.1` (`Apache-2.0`, commit `e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`), not made by, endorsed by, or affiliated with TerminalMC, NotRyken, Siphalor, Roundaround, or Mojang/Microsoft. Preserves nested **Mouse Wheelie** (`Apache-2.0`) and **Inventory Management** (`MIT`) notices in `assets/clientsort/license/` and `THIRD_PARTY_NOTICES.md`. Requires Marrow `v0.3.8+` (`47465913+`, `SDK_SCHEMA_HASH = 0x820F30BED43AFD52`).

**Full Changelog**: https://github.com/MarrowMC/clientsort/commits/v0.0.1
