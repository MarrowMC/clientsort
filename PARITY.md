# ClientSort Parity Manifest

- **Mod ID / Repo:** `clientsort` (`https://github.com/MarrowMC/clientsort`)
- **Minecraft Resource Namespace:** `clientsort`
- **Upstream:** `https://github.com/TerminalMC/ClientSort`
- **Pinned Branch / Tag / Commit:** `mc26.4` / `v3.106.0+26.4.1-fabric` (`v3.106.0+26.4.1-neoforge`) / `e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`
- **Upstream License:** `Apache-2.0` (with nested `Apache-2.0` Mouse Wheelie and `MIT` Inventory Management notices preserved in `assets/clientsort/license/` and `THIRD_PARTY_NOTICES.md`)
- **Target Minecraft / Marrow Snapshot:** `26.4.1` / `marrow 0.3.6` (`37aa786a`, `SDK_SCHEMA_HASH = 0x5FFF3E4893EE68DA`, includes Pillar A `#420`)
- **Status:** `BLOCKED_ON_CORE` (Pillar A `mousetweaks.md` `GAP-1..7a` is resolved and wired live in `live_menu.blood` + `lib.blood`: inline 13x13 trigger buttons, `HOOK_SCREEN_MOUSE`, survival `Sort`/`Fill Stacks`/`Restock`/`Transfer`, `SelectorScreen`, `EditorScreen`, and the 7-tab native `ConfigScreen`. Remaining gaps `GAP-CS-1..10` and `GAP-7b`/`GAP-MM-02` block 100% parity and `v0.0.1`).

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
| Keybinds | 6 | `edit`, `cancelAuto`, `op.sort` (MMB), `op.stackFill`, `op.matchTransfer`, `op.transfer` |
| Commands | 2 | Client `/clientsort` (fall-through for args), Server `/clientsort reload` (perm level 2) |
| Client config options | 31 | Plus 6 keybinds, non-persistent `showDebugInfo`, and `darkModeButtons` (for bundled dark-mode pack) |
| Server config options | 6 | `validationActiveServer`, `validateItemType`, `validateStackSize`, `validateStackSizeThreshold`, `alwaysLogUnexpectedResults`, `classPolicies` |
| Default client / server policies | 11 / 4 | Plus 1 default `screenClassBlacklist` and 21 legacy `class_*` upgrade mappings |
| Network payloads | 8 (+2) | 4 C2S + 4 S2C upstream payloads, plus `hello_c2s`/`hello_s2c` capability handshake |
| Textures / sprites | 44 | `icon.png` (512x512), 21 light 13x13 sprites, 21 dark 13x13 sprites, `pack.png` (13x13) |
| Built-in optional resource packs | 1 | `clientsort-dark-mode` |
| Bundled `.ogg` sounds / fonts | 0 / 0 | Uses vanilla/registered `SoundEvent` (default `minecraft:block.note_block.xylophone`) |
| Language files | 3 | `en_us.json` (206 keys), `ru_ru.json` (209 keys), `zh_cn.json` (207 keys); 622 `MLOC2` entries |

## Detailed Parity Matrix

Status values: `done` (implemented and verified on `f2ab81b0`), `blocked:<gap>` (pure Blood implementation and unit/SimHost tests complete where noted; live MC `26.4.1` wiring awaits the named Marrow core gap).

### 1. Core Inventory Operations & Operators

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `OP-01` | Survival `collect` (merge partial stacks, backwards src / forwards dst) | `ClientSurvivalOperator.collect` | `done` | Wired live on Pillar A (`37aa786a`); custom `mayPlace` tracked in `GAP-CS-1` |
| `OP-02` | Survival `sort` (cycle-following `PICKUP`, equal-count skip, 5-click working-slot swap) | `ClientSurvivalOperator.sort` | `done` | Wired live on Pillar A; 10,000-step randomized conservation test passes |
| `OP-03` | Bundle swap button (`RMB` when `!bundlesUseRightClick`, `LMB` when `true`) | `ClientSurvivalOperator.sort` | `done` | Wired live via `MENU_SLOT_FLAG_IS_BUNDLE` + `#minecraft:bundles` |
| `OP-04` | Survival `fillStacks` (top up partial dst stacks only, return remainder) | `ClientSurvivalOperator.fillStacks` | `done` | Wired live on Pillar A |
| `OP-05` | Survival `matchTransfer` (Restock; `alwaysMatchByType` + `typeMatchTags`) | `ClientSurvivalOperator.matchTransfer` | `done` | Wired live on Pillar A + `Data.tag_has` |
| `OP-06` | Survival `transfer` (partial-first then empty, `transferReverseOrder`, `mayPlace`) | `ClientSurvivalOperator.transfer` | `blocked:GAP-CS-1` | Wired live (incl. `#minecraft:shulker_boxes` guard); arbitrary `menu_slot_may_place(dst, src)` awaits `GAP-CS-1` |
| `OP-07` | Creative `collect` + `sort` (`CreativeModeInventoryScreen`) | `ClientCreativeOperator` | `blocked:GAP-CS-1,GAP-CS-6` | `plan_creative_sort` + `-9` translation done; `SlotWrapper.target` & creative apply await core |
| `OP-08` | Rate-limited `InteractionManager` (`interactionInterval` ms, default 10 ms) | `InteractionManager` | `blocked:GAP-CS-6` | `InteractionQueue` wired; sub-50 ms pacing awaits per-frame `MMA1` drain |
| `OP-09` | 2-slot `clientOpQueue` + `operatingClient` outside-click throw block | `SingleUseOperator`, `AbstractContainerScreenMixin` | `done` | Wired live in `on_screen_mouse` and `on_client_tick` |
| `OP-10` | Clear queue on container close / screen change / relog; spectator no-op | `LocalPlayerMixin`, `ClientPacketListenerMixin` | `done` | Tracks monotonic `screen_gen` in `on_client_tick` and `on_screen_mouse` |
| `OP-11` | `ServerOperator` (2-step `collect` -> `sort`, `stackFill`, `matchTransfer`, `transfer`, fallback) | `ServerOperator` | `blocked:GAP-CS-4` | `build_server_sort_mapping` + `ClientNetState` done; server menu API missing |
| `OP-12` | Auto operations (`autoOp`, `autoOpOther`, player/container tick delay, `cancelAuto`) | `TriggerButtonManager`, `TaskManager` | `blocked:GAP-CS-7` | `AutoOpScheduler` wired live; native `TBL_KEYBIND` `cancelAuto` awaits `GAP-CS-7` |

### 2. Sort Orders, Matching & Scoping

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `ORD-01` | `SortOrder.NONE` (no-op) | `SortOrder.NONE` | `done` | `order.blood`, zero-alloc |
| `ORD-02` | `SortOrder.ALPHABET` (case-insensitive hover name asc) | `SortOrder.ALPHABET` | `done` | `ITEM_TEXT_DISPLAY_NAME` is already `getHoverName()` in `Mc264ItemDetails` |
| `ORD-03` | `SortOrder.CREATIVE` (component-aware search-tab order + plain fallback + cache) | `SortOrder.CREATIVE`, `CreativeSearchOrder` | `blocked:GAP-CS-2` | Comparator done; live `CreativeModeTabs.searchTab()` index missing |
| `ORD-04` | `SortOrder.QUANTITY` (total item count desc, count-ignorant tie-break across types) | `SortOrder.QUANTITY` | `done` | Strict weak ordering via iterative stable merge sort |
| `ORD-05` | `SortOrder.RAW_ID` (`BuiltInRegistries.ITEM.getId` asc) | `SortOrder.RAW_ID` | `done` | Verified live on MC `26.4.1`: `RawIdCache` loaded 1686 item raw IDs |
| `ORD-06` | Modifier selection (`Shift` > `Ctrl`/`Cmd` > `Alt` > default) | `SortButton`, `AbstractContainerScreenMixin` | `done` | `select_sort_order` |
| `ORD-07` | Preset `startOverrideItems` / `endOverrideItems` (empty always last) | `SortOrder.comparePresetPriority` | `done` | `compare_preset_priority` + `OverrideCache` |
| `ORD-08` | `StackComparison` stages 1, 2, 5 (count desc, `CUSTOM_NAME`, damage asc) | `StackComparison` | `done` | `compare_equal_items` |
| `ORD-09` | `StackComparison` stages 3, 4 (`getTooltipLines`, `DYED_COLOR` HSB) | `StackComparison` | `blocked:GAP-CS-3` | `compare_tooltip_lines` & `rgb_to_hsb` done; host fields missing |
| `ORD-10` | `typeMatchTags` matching (`minecraft:` and `c:` + explicit `ns:path`) | `ClientSort.updateItemTags` | `blocked:GAP-CS-9` | `Data.tag_has` works for `minecraft:`/`c:`/`ns:path`; arbitrary-ns bare path awaits `GAP-06` |
| `ORD-11` | `Scope`, `HotbarScope`, `ExtraSlotScope`, `ContainerSingleItem`, slot grouping | `ContainerScreenHelper`, `CreativeContainerScreenHelper` | `blocked:GAP-CS-1` | Wired via `Slot.Section`; exact `slot.container` identity & `SINGLE_ITEM` await `GAP-CS-1` |

### 3. GUIs, Trigger Buttons, Editor & Overlays

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `GUI-01` | Inline 13x13 trigger buttons (Sort, Fill Stacks, Restock, Transfer; up/down) | `TriggerButtonManager`, `*Button` | `blocked:GAP-CS-8` | Wired live on Pillar A; widget-stratum z-order (under vanilla tooltips) & F1 await `GAP-CS-8` |
| `GUI-02` | Dual-policy AND visibility, `InventoryScreen` container skip, `screenClassBlacklist`, creative `INVENTORY` tab only | `TriggerButtonManager`, `CreativeModeInventoryScreenMixin` | `blocked:GAP-CS-1` | Wired live for registered `MenuType`s + Ender Chest + Inventory; `HorseInventoryMenu` & `screen_class` await `GAP-CS-1` |
| `GUI-03` | Anchor left/right, justify top-left/bottom-right, horizontal/vertical, `offsetFromSlot`, 4-op order, clamping | `TriggerButtonManager`, `TriggerButton` | `done` | Wired live to `MenuScreenInfo` + `MenuSlotMeta` |
| `GUI-04` | Button hover tooltips, disabled-op red strike line, `JEI` HUD exclusion rects | `TriggerButton` | `blocked:GAP-CS-8` | Wired live (`Ui.r#region(..., true)`); tooltip z-order awaits `GAP-CS-8` |
| `GUI-05` | `SelectorScreen` (toggle `showButtons`, `Back`, click button group to edit) | `SelectorScreen` | `done` | Wired live in `on_hud_2d` + `on_screen_mouse` + `on_input` |
| `GUI-06` | `ContainerEditorScreen` & `PlayerEditorScreen` (14 rail buttons, drag, arrow 1/6 px, RMB vis, Shift+RMB op, slot-ignore `X`, trace lines, 4 info lines, 3 confirm modals, `Ui.set_clipboard`) | `EditorScreen`, `ContainerEditorScreen`, `PlayerEditorScreen` | `blocked:GAP-CS-1` | Wired live (fixes upstream reordered-op split bug); `Split on Class` / `screen_class` / `playerInventoryTitle` await `GAP-CS-1` |
| `GUI-07` | Centered 100-tick server-error overlay & non-persistent debug slot overlay | `ClientSort.setOverlayMessage`, `AbstractContainerScreenMixin` | `done` | Wired live in `on_hud_2d` |
| `GUI-08` | Native 7-tab `ConfigScreen` (`General`, `Sorting`, `Matching`, `Sounds`, `Keybinds`, `Buttons`, `Policies`) | `ClothScreenProvider` | `done` | Verified live on MC `26.4.1` at `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) |
| `GUI-09` | `MarrowScreen` / `Ui.slot_ex` cross-mod container support & opt-out | Marrow interop | `done` | Wired via Pillar A `MENU_SCREEN_FLAG_MARROW_SCREEN` / `DISABLE_TWEAKS` / `MENU_SLOT_FLAG_IGNORED` |
| `GUI-10` | Mod Menu / `IConfigScreenFactory` config entrypoint | `ModMenuImpl`, `ClientSortNeoForge` | `blocked:GAP-CS-9` | `/clientsort` works live; cross-mod hook awaits `GAP-MM-02` / `MT-GAP-7b` |

### 4. Keybinds, Commands, Config & Audio

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `KEY-01` | 6 keybinds registered in vanilla Controls screen (incl. `SORT` = MMB default) + `options.txt` rebind | `KeybindManager` | `blocked:GAP-CS-7` | In-mod `Keybinds` tab + `.bcfg` persistence done; native `TBL_KEYBIND` unwired |
| `KEY-02` | In-screen key/mouse trigger + vanilla conflict guards (`keyPickItem`, `keyDrop`, `keySwapOffhand`, `keyHotbarSlots`) | `AbstractContainerScreenMixin` | `blocked:GAP-CS-7` | Wired live with default conflict checks; rebound vanilla keys & `EditBox` focus await `GAP-CS-7` |
| `CMD-01` | Client `/clientsort` (opens `ConfigScreen`, passes args through to server) | `client/command/Commands` | `done` | Verified live on MC `26.4.1` (Brigadier highlight tracked in `GAP-CS-9`) |
| `CMD-02` | Server `/clientsort reload` (`perm_level >= 2`) | `command/Commands` | `blocked:GAP-CS-9,MT-GAP-7b` | Reload + `perm_level >= 2` verified live & in `SimHost`; player chat reply & disk re-read await `GAP-RCH-10` / `Save.cfg_reload()` |
| `CFG-01` | All 31 client options + 6 keybinds + `darkModeButtons` persisted in `config/clientsort.bcfg` | `Config` | `done` | Verified live on MC `26.4.1`; `showDebugInfo` intentionally non-persistent |
| `CFG-02` | All 6 server options persisted under `server.*` in `config/clientsort.bcfg` | `ServerConfig` | `done` | Verified live on MC `26.4.1` |
| `CFG-03` | `ClassPolicy` & `ServerClassPolicy` data-string codecs, 11/4 defaults, 21 legacy `class_*` upgrades, `PolicyManager` | `ClassPolicy`, `ServerClassPolicy`, `PolicyManager` | `done` | Verified in `config_ui_tests.blood` and live `Policies` tab |
| `AUD-01` | Client-side interaction sounds (sort/other toggle, `SoundEvent` ID, interval, pitch ramp, volume, overlap) | `SoundManager` | `blocked:GAP-CS-5` | `SoundTracker` done & tested; `.Client` hooks cannot call `WorldWrite.play_sound` |

### 5. Networking, Assets, Localization & Security

| ID | Feature | Upstream Reference | Status | Notes |
|---|---|---|---|---|
| `NET-01` | 4 C2S + 4 S2C binary codecs + `hello_c2s`/`hello_s2c` handshake | `network/payload/*` | `done` | Strict bounded VarInt/UTF-8/Bool, zero trailing bytes, tested |
| `NET-02` | Server-side `CollectHandler`, `SortHandler`, `StackFillHandler`, `TransferHandler` + `SchemaValidator` + auto-blacklist | `network/handler/*` | `blocked:GAP-CS-4` | Pure atomic validator/executor + 2,000-step conservation done; live `ServerPlayer.containerMenu` access missing |
| `NET-03` | Client-side `*ResultHandler` (20-tick collect timeout, `useClientFallback`, error overlay) | `client/network/handler/*` | `done` | `ClientNetState` done & tested |
| `RES-01` | 21 light + 21 dark 13x13 widget sprites + `icon.png` + 4 nested license files | `assets/clientsort/**` | `done` | 50 assets packed in `.clot`; light & dark sprites verified live via `Ui.sprite` |
| `RES-02` | Built-in optional `clientsort-dark-mode` resource pack in `PackRepository` | `resourcepacks/clientsort-dark-mode` | `blocked:GAP-CS-9` | Copied verbatim + accessible via `darkModeButtons`; optional `PackRepository` entry missing |
| `LOC-01` | `en_us.json` (206), `ru_ru.json` (209), `zh_cn.json` (207) | `assets/clientsort/lang/*` | `done` | 622 `MLOC2` entries packed; runtime non-English switching noted under `GAP-TOP-07` |
| `SEC-01` | Zero-dupe, zero-void, `eq_id`/`meta_id` conservation, locked/result-slot immutability | All operators | `done` | 10,000-step client + 2,000-step server randomized tests pass; live container E2E checks `client.menu` & `server.player.open_menu` |
| `SEC-02` | Spoofed `NetC2s` hardening (bounds before policy, disjoint `src`/`dst`, bijection, alive, reach, dim, rate limit) | `PayloadHandler`, `SchemaValidator` | `done` | Fixes upstream pre-validation OOB and overlapping `src`/`dst` gaps |
| `SEC-03` | No ghost screens, two-step `Escape`, no backdrop click-through, no `PauseScreen` leak | `lib.blood`, `config_screen.blood` | `done` | Verified live on MC `26.4.1` (`178/178` 720p, `60/60` 1440p) |
| `E2E-01` | Full live gameplay E2E (chest, double chest, barrel, shulker, player inv, furnace, crafting table, creative order, audio `volumedetect`, `.webm` demo) | Playbook Phase 6 | `blocked:GAP-CS-1..8` | Verified live: ConfigScreen 720p (178/178), 1440p (60/60), live container/editor/shulker/furnace/player-inv 720p (168/168); final audio/creative-order/server-accel/video gate runs after `GAP-CS-1..8` |

## Upstream Compatibility Notes (Standalone Marrow)

- Upstream optional Fabric/NeoForge compat stubs (`ItemLocksCompat`, `LockedInSlotsCompat`, `StackTncCompat`, `ReloadWorkerMixin` for EMI, `WidgetContainerScreenMixin` for SuperMartijn642CoreLib) are intentionally omitted because Marrow is 100% standalone. External slot locking maps cleanly onto Marrow's `SLOT_F_IGNORED` (`mousetweaks.md` `GAP-1` / `GAP-6`), and `JEI` overlap is prevented via `Ui.r#region(..., true)` HUD exclusion rects.
