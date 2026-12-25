# ClientSort Parity Manifest

- **Mod ID / Repo:** `clientsort` (`https://github.com/MarrowMC/clientsort`)
- **Minecraft Resource Namespace:** `clientsort`
- **Upstream:** `https://github.com/TerminalMC/ClientSort`
- **Pinned Branch / Tag / Commit:** `mc26.4` / `v3.106.0+26.4.1-fabric` (`v3.106.0+26.4.1-neoforge`) / `e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`
- **Upstream License:** `Apache-2.0` (with nested `Apache-2.0` Mouse Wheelie and `MIT` Inventory Management notices preserved in `assets/clientsort/license/` and `THIRD_PARTY_NOTICES.md`)
- **Target Minecraft / Marrow Snapshot:** `26.4.1` / `marrow 0.3.7` (`47465913`, `SDK_SCHEMA_HASH = 0x820F30BED43AFD52`, staged for `v0.3.8`)
- **Status:** `SHIPPED` (`v0.0.1` - 51/51 `done`, 0 pending, 0 gaps remaining; 17/17 `marrow test`).

## Upstream Surface Counts

| Surface | Upstream Count | Notes |
|---|---:|---|
| Blocks / Items / Creative Tabs / Recipes / Worldgen / Entities / Effects / Fluids / Particles | 0 | Pure inventory-utility mod (client required, server optional) |
| Core inventory operations | 4 | `SORT`, `STACK_FILL`, `MATCH_TRANSFER` (Restock), `TRANSFER` (+ `COLLECT` sub-step) |
| Sort orders | 5 | `none`, `alphabet`, `creative`, `quantity`, `rawId` |
| `StackComparison` tie-break stages | 5 | Count desc, custom name, tooltip lines, dye HSB, damage asc |
| Operators | 3 | `ClientSurvivalOperator`, `ClientCreativeOperator`, `ServerOperator` |
| Trigger button widgets | 4 | `SortButton`, `StackFillButton`, `MatchTransferButton`, `TransferButton` (13x13, up/down) |
| Screens / overlays | 5 | `ConfigScreen` (7 tabs), `SelectorScreen`, `ContainerEditorScreen`, `PlayerEditorScreen`, warning/debug overlays |
| Keybinds | 6 | `edit`, `cancel_auto`, `op.sort` (MMB), `op.stack_fill`, `op.match_transfer`, `op.transfer` (`TBL_KEYBIND`) |
| Commands | 2 | Client `/clientsort` (and `/clientsort config`), Server `/clientsort reload` (perm level 2), Brigadier `MCMD` |
| Client config options | 31 | Plus 6 keybinds, non-persistent `showDebugInfo`, and `darkModeButtons` (for bundled dark-mode sprites) |
| Server config options | 6 | `validationActiveServer`, `validateItemType`, `validateStackSize`, `validateStackSizeThreshold`, `alwaysLogUnexpectedResults`, `classPolicies` |
| Default client / server policies | 11 / 4 | Plus 1 default `screenClassBlacklist` and 21 legacy `class_*` upgrade mappings |
| Network payloads | 8 (+2) | 4 C2S + 4 S2C upstream payloads, plus `hello_c2s`/`hello_s2c` capability handshake |
| Textures / sprites | 44 | `icon.png` (512x512), 21 light 13x13 sprites, 21 dark 13x13 sprites, `pack.png` (13x13) |
| Built-in optional resource packs | 1 | `clientsort-dark-mode` (preserved verbatim; active via `darkModeButtons`, see deferred `GAP-CS-9.1` note below) |
| Bundled `.ogg` sounds / fonts | 0 / 0 | Uses vanilla/registered `SoundEvent` (default `minecraft:block.note_block.xylophone`) |
| Language files | 3 | `en_us.json` (209 keys), `ru_ru.json` (212 keys), `zh_cn.json` (210 keys); 631 `MLOC2` entries (includes 3 lowercase `TBL_KEYBIND` aliases per locale) |

## Detailed Parity Matrix

Status values: `done` (implemented and verified on `47465913`).

### 1. Core Inventory Operations & Operators

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `OP-01` | Survival `collect` (merge partial stacks, backwards src / forwards dst) | `ClientSurvivalOperator.collect` | `done` | Wired live via `MenuWrite.menu_click` and `Ui.menu_slot_meta_ex` |
| `OP-02` | Survival `sort` (cycle-following `PICKUP`, equal-count skip, 5-click working-slot swap) | `ClientSurvivalOperator.sort` | `done` | Wired live with `Ui.menu_slot_may_place` bitset; 10,000-step randomized conservation test passes |
| `OP-03` | Bundle swap button (`RMB` when `!bundlesUseRightClick`, `LMB` when `true`) | `ClientSurvivalOperator.sort` | `done` | Wired live via `MENU_SLOT_FLAG_IS_BUNDLE` + `#minecraft:bundles`; non-empty bundle verified live |
| `OP-04` | Survival `fillStacks` (top up partial dst stacks only, return remainder) | `ClientSurvivalOperator.fillStacks` | `done` | Verified live via both `j` keybind and `StackFill` button |
| `OP-05` | Survival `matchTransfer` (Restock; `alwaysMatchByType` + `typeMatchTags`) | `ClientSurvivalOperator.matchTransfer` | `done` | Verified live via button and `k` keybind with `Data.tag_has` + `Data.tag_ids` |
| `OP-06` | Survival `transfer` (partial-first then empty, `transferReverseOrder`, `mayPlace`) | `ClientSurvivalOperator.transfer` | `done` | Wired live with exact pairwise `Ui.menu_slot_may_place(dst, src)` and shulker non-nesting |
| `OP-07` | Creative `collect` + `sort` (`CreativeModeInventoryScreen`) | `ClientCreativeOperator` | `done` | Wired live via `MenuWrite.menu_creative_apply` + unwrapped `SlotWrapper` (`MENU_SLOT_EX_WRAPPED`) |
| `OP-08` | Rate-limited `InteractionManager` (`interactionInterval` ms, default 10 ms) | `InteractionManager` | `done` | Drained per frame in `on_hud_phase` / `on_hud_2d` (host `onGuiExtract` `MMA1` drain) and `on_client_tick` |
| `OP-09` | 2-slot `clientOpQueue` + `operatingClient` outside-click throw block | `SingleUseOperator`, `AbstractContainerScreenMixin` | `done` | Wired live in `on_screen_mouse` and `on_client_tick` |
| `OP-10` | Clear queue on container close / screen change / relog; spectator no-op | `LocalPlayerMixin`, `ClientPacketListenerMixin` | `done` | Tracks monotonic `screen_gen` in `on_client_tick`, `on_screen_mouse`, and `on_world_load` |
| `OP-11` | `ServerOperator` (2-step `collect` -> `sort`, `stackFill`, `matchTransfer`, `transfer`, fallback) | `ServerOperator` | `done` | Wired live in `lib.blood` + `server_menu.blood` with post-collect `state_id` sync and `useClientFallback` |
| `OP-12` | Auto operations (`autoOp`, `autoOpOther`, player/container tick delay, `cancelAuto`) | `TriggerButtonManager`, `TaskManager` | `done` | `AutoOpScheduler` wired live with native `TBL_KEYBIND` `key.clientsort.cancel_auto` |

### 2. Sort Orders, Matching & Scoping

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `ORD-01` | `SortOrder.NONE` (no-op) | `SortOrder.NONE` | `done` | `order.blood`, zero-alloc |
| `ORD-02` | `SortOrder.ALPHABET` (case-insensitive hover name asc) | `SortOrder.ALPHABET` | `done` | Verified live (`Ctrl` + Sort) via `ITEM_TEXT_DISPLAY_NAME` (`getHoverName()`) |
| `ORD-03` | `SortOrder.CREATIVE` (component-aware search-tab order + plain fallback + cache) | `SortOrder.CREATIVE`, `CreativeSearchOrder` | `done` | Wired live via `Ui.menu_item_creative_order` and verified on MC `26.4.1` |
| `ORD-04` | `SortOrder.QUANTITY` (total item count desc, count-ignorant tie-break across types) | `SortOrder.QUANTITY` | `done` | Strict weak ordering via iterative stable merge sort; verified live (`Shift` + Sort) |
| `ORD-05` | `SortOrder.RAW_ID` (`BuiltInRegistries.ITEM.getId` asc) | `SortOrder.RAW_ID` | `done` | Verified live (`Alt` + Sort); `RawIdCache` loaded 1686 item raw IDs |
| `ORD-06` | Modifier selection (`Shift` > `Ctrl`/`Cmd` > `Alt` > default) | `SortButton`, `AbstractContainerScreenMixin` | `done` | `select_sort_order`, verified live for all 4 active orders |
| `ORD-07` | Preset `startOverrideItems` / `endOverrideItems` (empty always last) | `SortOrder.comparePresetPriority` | `done` | `compare_preset_priority` + `OverrideCache` |
| `ORD-08` | `StackComparison` stages 1, 2, 5 (count desc, `CUSTOM_NAME`, damage asc) | `StackComparison` | `done` | Verified live (`"Lucky Rock"`, undamaged before `damage=250`) |
| `ORD-09` | `StackComparison` stages 3, 4 (`getTooltipLines`, `DYED_COLOR` HSB) | `StackComparison` | `done` | Wired live via `Ui.menu_item_meta` + `Ui.item_tooltip_lines` (Bane III before Sharpness V) and `MenuSlotMetaEx.dye_rgb` (Red -> Green -> Blue) |
| `ORD-10` | `typeMatchTags` matching (all namespaces for bare paths + explicit `ns:path`) | `ClientSort.updateItemTags` | `done` | `override_cache_expand_live_tags` expands bare paths across all namespaces via `Data.tag_ids(TAG_KIND_ITEM)` |
| `ORD-11` | `Scope`, `HotbarScope`, `ExtraSlotScope`, `ContainerSingleItem`, slot grouping | `ContainerScreenHelper`, `CreativeContainerScreenHelper` | `done` | Exact `slot.container` identity group and `MENU_SLOT_EX_SINGLE_ITEM` from `Ui.menu_slot_meta_ex` |

### 3. GUIs, Trigger Buttons, Editor & Overlays

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `GUI-01` | Inline 13x13 trigger buttons (Sort, Fill Stacks, Restock, Transfer; up/down) | `TriggerButtonManager`, `*Button` | `done` | Sprites drawn in `HOOK_HUD_PHASE` (`HUD_PHASE_CONTAINER_WIDGETS`) under vanilla tooltips/carried items and visible under `F1` |
| `GUI-02` | Dual-policy AND visibility, `InventoryScreen` container skip, `screenClassBlacklist`, creative `INVENTORY` tab only | `TriggerButtonManager`, `CreativeModeInventoryScreenMixin` | `done` | Exact `MENU_SCREEN_TEXT_*` (screen/menu/container class + superclass chain) and `MENU_SCREEN_FLAG_INVENTORY_SCREEN` |
| `GUI-03` | Anchor left/right, justify top-left/bottom-right, horizontal/vertical, `offsetFromSlot`, 4-op order, clamping | `TriggerButtonManager`, `TriggerButton` | `done` | Wired live to `MenuScreenInfo` + `MenuSlotMeta` |
| `GUI-04` | Button hover tooltips, disabled-op red strike line, `JEI` HUD exclusion rects | `TriggerButton` | `done` | Strike line in `HUD_PHASE_CONTAINER_WIDGETS`; semantic nodes, tooltips, and `Ui.r#region(..., true)` in `HOOK_HUD_2D` |
| `GUI-05` | `SelectorScreen` (toggle `showButtons`, `Back`, click button group to edit) | `SelectorScreen` | `done` | Verified live via `o` keybind and `Back` button |
| `GUI-06` | `ContainerEditorScreen` & `PlayerEditorScreen` (14 rail buttons, drag, arrow 1/6 px, RMB vis, Shift+RMB op, slot-ignore `X`, trace lines, 4 info lines, 3 confirm modals, `Ui.set_clipboard`) | `EditorScreen`, `ContainerEditorScreen`, `PlayerEditorScreen` | `done` | Verified live (cancel, save, `Shift+Right` nudge to `(2, 0)`, slot 0 ignore, RMB enable `StackFill`, exact `ContainerScreen` class and `playerInventoryTitle`) |
| `GUI-07` | Centered 100-tick server-error overlay & non-persistent debug slot overlay | `ClientSort.setOverlayMessage`, `AbstractContainerScreenMixin` | `done` | Wired live in `on_hud_2d` |
| `GUI-08` | Native 7-tab `ConfigScreen` (`General`, `Sorting`, `Matching`, `Sounds`, `Keybinds`, `Buttons`, `Policies`) | `ClothScreenProvider` | `done` | Verified live at `1280x720` (`guiScale: 2`, incl. 43-char single `type_text`) and `3440x1440` (`guiScale: 3`) |
| `GUI-09` | `MarrowScreen` / `Ui.slot_ex` cross-mod container support & opt-out | Marrow interop | `done` | Wired via `MENU_SCREEN_FLAG_MARROW_SCREEN` / `DISABLE_TWEAKS` / `MENU_SLOT_FLAG_IGNORED` |
| `GUI-10` | Mod Menu / `IConfigScreenFactory` config entrypoint | `ModMenuImpl`, `ClientSortNeoForge` | `done` | `has_config_screen: true`, `MCAT` metadata, and `on_screen_lifecycle` (`SCREEN_EVENT_OPEN_CONFIG` -> `Ui.open_local_screen_ex`) |

### 4. Keybinds, Commands, Config & Audio

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `KEY-01` | 6 keybinds registered in vanilla Controls screen (incl. `SORT` = MMB default) + `options.txt` rebind | `KeybindManager` | `done` | `content.blood` exports 6 `TBL_KEYBIND` entries (`mcnt: 6`), seeds `key.clientsort.op.sort` to `key.mouse.middle` once, and syncs bidirectionally with `options.txt` |
| `KEY-02` | In-screen key/mouse trigger + vanilla conflict guards (`keyPickItem`, `keyDrop`, `keySwapOffhand`, `keyHotbarSlots`) | `AbstractContainerScreenMixin` | `done` | Wired live via `Input.raw_event` + `HOOK_SCREEN_MOUSE` + `native_vanilla_conflicts` mirrored from `Options.keyMappings` |
| `CMD-01` | Client `/clientsort` (opens `ConfigScreen`, passes args through to server) | `client/command/Commands` | `done` | Registered in Brigadier (`MCMD`), verified non-red in chat and live on MC `26.4.1` |
| `CMD-02` | Server `/clientsort reload` (`perm_level >= 2`) | `command/Commands` | `done` | Brigadier `perm_level: 2` + `WorldWrite.send_player_message` chat feedback verified live on MC `26.4.1` |
| `CFG-01` | All 31 client options + 6 keybinds + `darkModeButtons` persisted in `config/clientsort.bcfg` | `Config` | `done` | Verified live across save/quit/relaunch; `showDebugInfo` intentionally non-persistent |
| `CFG-02` | All 6 server options persisted under `server.*` in `config/clientsort.bcfg` | `ServerConfig` | `done` | Verified live on MC `26.4.1` |
| `CFG-03` | `ClassPolicy` & `ServerClassPolicy` data-string codecs, 11/4 defaults, 21 legacy `class_*` upgrades, `PolicyManager` | `ClassPolicy`, `ServerClassPolicy`, `PolicyManager` | `done` | Verified in `config_ui_tests.blood`, live `Policies` tab, and `EditorScreen` persistence |
| `AUD-01` | Client-side interaction sounds (sort/other toggle, `SoundEvent` ID, interval, pitch ramp, volume, overlap) | `SoundManager` | `done` | Wired live via `Ui.play_client_sound` on `SOUND_SOURCE_MASTER`; `allowSoundOverlap = false` uses `120 ms` minimum spacing (see note below) |

### 5. Networking, Assets, Localization & Security

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `NET-01` | 4 C2S + 4 S2C binary codecs + `hello_c2s`/`hello_s2c` handshake | `network/payload/*` | `done` | Strict bounded VarInt/UTF-8/Bool, zero trailing bytes; live `accel_ready: true` handshake verified |
| `NET-02` | Server-side `CollectHandler`, `SortHandler`, `StackFillHandler`, `TransferHandler` + `SchemaValidator` + auto-blacklist | `network/handler/*` | `done` | `server_menu.blood` wired to `WorldRead.player_menu_*` and `WorldWrite.player_menu_permute`/`player_menu_move` |
| `NET-03` | Client-side `*ResultHandler` (20-tick collect timeout, `useClientFallback`, error overlay) | `client/network/handler/*` | `done` | `ClientNetState` + `deferred_sort` (`state_id` sync) + `deferred_fallback` wired live |
| `RES-01` | 21 light + 21 dark 13x13 widget sprites + `icon.png` + 4 nested license files | `assets/clientsort/**` | `done` | 50 assets packed in `.clot` and `clientsort-assets-*.zip`; light & dark sprites verified live |
| `RES-02` | Dark-mode button sprites (`clientsort-dark-mode`) | `resourcepacks/clientsort-dark-mode` | `done` | Preserved verbatim in `resourcepacks/clientsort-dark-mode/` and active live via `darkModeButtons` (`widget_dark/`); optional `PackRepository` registration (`GAP-CS-9.1`) deferred, see below |
| `LOC-01` | `en_us.json` (209), `ru_ru.json` (212), `zh_cn.json` (210) | `assets/clientsort/lang/*` | `done` | 631 `MLOC2` entries packed (622 upstream + 9 lowercase `TBL_KEYBIND` aliases) |
| `SEC-01` | Zero-dupe, zero-void, `eq_id`/`meta_id` conservation, locked/result-slot immutability | All operators | `done` | 10,000-step client + 2,000-step server randomized tests + live `server.player.open_menu` & `/data get` SNBT conservation pass |
| `SEC-02` | Spoofed `NetC2s` hardening (bounds before policy, disjoint `src`/`dst`, bijection, alive, non-negative `container_id`, rate limit) | `PayloadHandler`, `SchemaValidator` | `done` | Fixes upstream pre-validation OOB and overlapping `src`/`dst` gaps; rejects `-1` wildcard `container_id` |
| `SEC-03` | No ghost screens, two-step `Escape`, no backdrop click-through, no `PauseScreen` leak | `lib.blood`, `config_screen.blood` | `done` | Verified live at `1280x720` and `3440x1440` and across relaunch |
| `E2E-01` | Full live gameplay E2E (all 8 containers at 720p & 1440p, audio `volumedetect`, `.webm` demo, relaunch) | Playbook Phase 6 | `done` | `01_config_screen_720p` (183/183), `02_config_screen_1440p` (271/271), `03_live_container_720p` (684/684, `relaunch=true`), `04_audio_demo_720p` (444/444, isolated WAV `max_volume -11.3 dB`, `mean_volume -39.3 dB`) |

## Deferred Non-Blocking Notes & Standalone Compatibility

- **Optional built-in resource pack (`GAP-CS-9.1`, deferred):** `resourcepacks/clientsort-dark-mode/` is kept verbatim in this repository, and all 21 dark-mode sprites are packed under `assets/clientsort/textures/gui/sprites/widget_dark/` and toggled live through `darkModeButtons` (`/clientsort` -> `Buttons`). Exposing `resourcepacks/<id>/` as an optional built-in `PackRepository` entry is deferred pending Marrow `ui48` `Ui.sprite` reload invalidation; it is not a gameplay blocker because `darkModeButtons` works directly in config.
- **Per-voice sound stop (`allowSoundOverlap = false`):** `Ui.play_client_sound` in SDK `0.3.7` is fire-and-forget without a `SoundManager.stop` voice handle, so `allowSoundOverlap = false` enforces a `120 ms` minimum gap (`SOUND_NO_OVERLAP_MIN_MS`) between emitted cues.
- **Standalone Marrow:** Upstream optional Fabric/NeoForge compat stubs (`ItemLocksCompat`, `LockedInSlotsCompat`, `StackTncCompat`, `ReloadWorkerMixin` for EMI, `WidgetContainerScreenMixin` for SuperMartijn642CoreLib) are intentionally omitted because Marrow is 100% standalone. External slot locking maps onto Marrow's `MENU_SLOT_FLAG_IGNORED`, and `JEI` overlap is prevented via `Ui.r#region(..., true)` HUD exclusion rects.
