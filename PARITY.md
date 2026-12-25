# Modern Industrialization Parity Manifest (`PARITY.md`)

- **Upstream:** `AztechMC/Modern-Industrialization` tag `2.5.14` (`8f085cc9cef82169047c06f5d67c17af0fb42d76`, `MIT AND CC0-1.0`)
- **Port:** `MarrowMC/modernindustrialization` (unofficial standalone Marrow port, Minecraft `26.4.1`, Blood `0.0.23`, resource namespace `modern_industrialization`)
- **Status:** `SHIPPED` (`v0.0.2`, `32/32` applicable subsystems `done`, `0` open core follow-ups, `1` optional third-party compat row `n/a`)
- **Verified runtime:** `marrow 0.3.10` (`snap-ea87bda8`, `SDK_SCHEMA_HASH = 0xAB1CF759741AB108`, `sdk: "^0.3.9"`, `include_c_tags: true`)

## Summary Counts

| Category | Upstream `2.5.14` | Ported | Status |
| --- | --- | --- | --- |
| Real blocks (excl. 72 fluid-name dummy blocks) | 234 | 234 | `done` (108 machines, 1 pipe, 8 tanks, 8 barrels, 3 special, 106 static) |
| Items (excl. 18 AE2-only items) | 829 | 829 | `done` (233 block-items + 596 standalone) |
| Fluids (`TBL_FLUID` + `MFLX_NO_BLOCK`) + buckets | 72 | 72 | `done` (all 72 non-placeable, matching `MIFluid.java`) |
| Pipes & cables (excl. 17 AE2 `me_wire`) | 44 | 44 | `done` (17 item, 17 fluid, 10 cables; 3-in-1 block) |
| Vanilla-type recipes (excl. 232 compat-gated) | 872 | 872 | `done` (563 shaped, 200 shapeless, 56 smelting, 52 blasting, 1 smithing) |
| MI machine recipes (23 types) | 1,908 | 1,908 | `done` (+ 56 MI + 110 vanilla smelting = 2,074 CSR rows, plus live smelting/stonecutting/compostable) |
| Forge Hammer recipes | 181 | 181 | `done` |
| Loot tables | 218 | 218 | `done` (217 blocks + `industrialist_gift`, migrated to `26.4.1`) |
| Advancements | 72 | 72 | `done` (4 `MCRT` custom triggers) |
| Tags (`c`, `minecraft`, `modern_industrialization`) | 489 | 495 | `done` (incl. `acquirable_job_site`, 5 `villager_trade` level tags, 2 drill/chainsaw mineable; `320 c:*` tags fused) |
| Villager POI, profession & trades | 1 / 1 / 23 | 1 / 1 / 23 | `done` (`MPOI` + `MVPR` + 5 `26.4.1` `trade_set`s + 23 `villager_trade` JSONs) |
| Worldgen ore features | 20 | 20 | `done` (10 stone + 10 deepslate via `HOOK_CHUNK_GEN`) |
| Localizations | 14 (17,962 keys) | 14 (17,964 keys) | `done` (0 em dashes) |
| Keybinds | 2 | 2 | `done` (`toggle_flight` V, `toggle_3x3` Y) |
| Custom sounds (`.ogg`) | 0 | 0 | `done` (uses vanilla sounds) |

## Subsystem Parity Table

| # | Surface / Subsystem | Exact Upstream Scope | Status | Notes |
| --- | --- | --- | --- | --- |
| 1 | Static blocks & materials | 106 blocks (ores, deepslate ores, storage/raw blocks, casings, pipe casings, hulls, coils, `fire_clay_bricks`, `fusion_chamber`, `industrial_tnt`, `nuke`) | `done` | Exact `6000` blast resistance on quantum/blastproof/nuclear/iridium; `industrial_tnt`/`nuke` instabreak + `MBLX_IGNITED_BY_LAVA` |
| 2 | Material parts & components | 446 plain items + 10 rarity/template/upgrade items + edible `mixed_ingot_iridium` (20 food, 1.0 sat) | `done` | 14 MI furnace fuels set via `MITX.fuel_burn_ticks` |
| 3 | Fluids & buckets | 72 `MIFluids` (exact RGB, opacity, gas density `-1000`, `eu_per_mb`) + 72 `*_bucket` (`craft_remainder: minecraft:bucket`, colored display name) | `done` | `MFLX_NO_BLOCK` + `textures/block/fluid/*_still.png` |
| 4 | Creative tab | `modern_industrialization:general`, icon `forge_hammer`, all 829 items | `done` | Linked by `id_hash` (multi-mod safe; well under `MAX_CREATIVE_TAB_STACKS = 2048`) |
| 5 | Forge Hammer & 4 hammers | `forge_hammer` (4-box `MSH2` shape, 6.0/1200, anvil sound), `iron/steel/diamond/netherite_hammer` (1666/4333/10406/13540 dur), 181 recipes, GUI | `done` | 4-col scrollable grid, shift-craft, refund on close |
| 6 | Single-block crafting machines | 27 machines across 14 families (bronze/steel/electric) | `done` | Exact slot layouts, `active` + `facing` + `hull` (`0..4`) models |
| 7 | Overclocking, upgrades, hulls, modules | `CrafterComponent` exact `getRecipeMaxEu` + `O(1)` `maxEffTicks`, 5 upgrades, 4 hull swaps, `redstone_control_module` (high/low), `overdrive_module`, gunpowder 2x OC, lubricant 25 mB/t | `done` | `@budget(max_heap_allocs: 0)` |
| 8 | Slot locking & auto-extract | Per-slot & lock-all, `[I]`/`[F]` auto-extract, `wrench` output/facing rotation (`EV_FLAG_USE_FIRST`), dynamic output-face overlays | `done` | Live verified with `Electric Macerator`, `Bronze Boiler`, and sneak-RMB wrench |
| 9 | In-place `steel_upgrade` | Bronze -> steel machine/hatch upgrade preserving contents + `used_steel_upgrade` trigger | `done` | Live verified (`Upgrade Like a Boss` advancement) |
| 10 | Single-block special machines | 27 machines: 2 boilers, 3 water pumps, 3 steam turbines, 3 diesel gens, 5 storage units, 8 transformers, `configurable_chest`, `configurable_tank`, `replicator` | `done` | Exact `CableTier` EU (`32/128/1024/8192/128M`, `max_transfer = 8x`) |
| 11 | Special utility blocks | `trash_can` (voids item/fluid/EU), `creative_storage_unit` (infinite all-tier EU) | `done` | `PortBus` registered |
| 12 | Multiblock hatches | 33 hatches (10 item, 10 fluid, 10 energy, 2 nuclear, 1 large tank) | `done` | Linked to controllers on rematch |
| 13 | Multiblock controllers (all 21) | `coke_oven`, `steam_blast_furnace`, `steam_quarry`, `electric_quarry`, `electric_blast_furnace` (2 coils), 4 large boilers, `oil_drilling_rig`, `vacuum_freezer`, `distillation_tower` (1..32), `large_diesel_generator`, `large_steam_turbine`, `heat_exchanger`, `pressurizer`, `implosion_compressor`, `nuclear_reactor` (4 sizes), `large_tank` (75 sizes), `fusion_reactor`, `plasma_turbine` | `done` | Exact `ShapeMatcher.toWorldPos` 4-cardinal rotation + `built_multiblock` `MCRT` |
| 14 | Multiblock hologram preview | Translucent textured `BlockState` preview when holding wrench/hatch | `done` | Wired via `Gpu.world_block_draw` (`0.75` scale, `0xD8F3FFB0` translucent, `FULLBRIGHT \| DEPTH_BIAS`) + cyan/red/green wireframes + crosshair label |
| 15 | Nuclear Reactor 2D simulation & GUI | 15 fuel rods, 3 absorbables, 2 heat exchangers, 4 coolants (`deuterium`/`tritium` `/81`), `MAX_SPLIT=30`, 10-substep heat diffusion, `8192` EU/t boiling, depletion, 2D GUI (`Itm`/`Tmp`/`Flx`) | `done` | `@budget(max_heap_allocs: 0)` with fixed 121-cell buffers |
| 16 | Tanks & Barrels (in-world + `MCP1` + tooltip) | 8 tanks + 8 barrels (iron..quantum + creative), 3D fluid level (gas from top), 3D barrel item + count, lock, comparator, `MCP1` keep-contents, bundle stack-click, sneak-RMB wrench dismantle, `BarrelTooltipComponent` | `done` | Inline recessed-slot item icon + count via `Ui.tooltip_add_component`; verified across save/quit/relaunch |
| 17 | Barrel Creative-mode mining delay | Creative survival-speed mining on all 8 barrels | `done` | Wired via `WorldWrite.set_block_mining` (`MINING_FLAG_CREATIVE_MINE_FRONT \| SIDE \| KEEP_HARDNESS`) |
| 18 | `TankItem` 3D fluid-in-icon | Dynamic 3D fluid cuboid inside inventory/hotbar/held tank icon (liquids from bottom, gases from top) | `done` | Wired via `marrow:fluid_tank` on all 8 tank `items/*.json` (`gas_from_top: true`, `min_fill_px: 0.5`) |
| 19 | Multi-pipe-in-one-block logistics & 3D | 44 pipes/cables, up to 3/block, priority, whitelist/blacklist, 21-slot filter, 4 motor upgrades, `config_card` copy/paste + camouflage, Item/Fluid Pipe GUI (`204px` / `156px`), break drops all 3 + upgrades | `done` | Live verified 3-in-1 block + `functionalstorage` and `storagedrawers` `PortBus` co-loads |
| 20 | `PipeBlock` dynamic `VoxelShape` & pick-block | Per-position multi-AABB outline/collision/raycast + sub-pipe `getCloneItemStack` + camouflage shape mimic | `done` | `MBLX_DYNAMIC_SHAPE` + `WorldWrite.set_block_shape` (merged axes + collars, max `27 <= 32` boxes, rebound on reload, raycast-driven `pick_item_hash`) + `set_block_imitate` for camo |
| 21 | Dynamic `Furnace` smelting lookup | `RecipeConversions.ofSmelting` for arbitrary modded/datapack smelting | `done` | Wired via `WorldRead.match_cooking` (`COOKING_SMELTING`) into zero-alloc `DynRecipe` (persisted in `MISV` v2) |
| 22 | `RecipeConversions` stonecutter & compostable | `ofStonecutting` (`cutting_machine`, `2 EU/t`, `200t`, `1 mB` lubricant, honors locked output + overlap trigger) and `ofCompostable` (`centrifuge`, `8 EU/t`, `200t`, `prob * 1000 mB` `plant_oil`) | `done` | Wired via `WorldRead.match_stonecutting` (paged) and `marrow.item_compost_chance_bps`; live verified (`stone` -> `Chiseled Stone Bricks`, `wheat` -> `650 mB` `Plant Oil`) |
| 23 | Dynamic `COOKING_FUEL` burn-time query | Arbitrary vanilla/modded/datapack fuels + crafting remainders in boilers, `steam_mining_drill`, and tooltips | `done` | Wired via `WorldRead.item_fuel_info` (server) and `WorldRead.item_craft_props` (client tooltips); live verified (`crafting_table` in `Bronze Boiler`) |
| 24 | `Steam Mining Drill` & `Diesel` tools | Water/fuel `MCP1`, stack-click fueling, `Y` 3x3 toggle, 3x3 break, `MITX_FLAG_NO_BREAK_RESET`, dynamic mining speed (`0.0` empty / `4x` 1x1 / slowest-block 3x3 for Steam; `1.0` empty / `1 + eu/8` fueled for Diesel), live `Silk Touch` / `Fortune III` `minecraft:enchantments` toggle (no glint), shovel/axe `BLOCK_TRANSFORMER`, anvil rename-only | `done` | Wired via `TRAIT_STAT_BREAK_SPEED_MULT`, `player_set_break_speed_mult`, `component_intern_snbt`, `item_set_default_components_snbt`, `item_set_enchant_filter` (all 43 vanilla enchantments), and `.AnvilEval` veto/clear (blocks Survival, Creative, and modded-enchant combines while keeping rename-only) |
| 25 | `Diesel Jetpack` | `V` toggle, `MCP1` fluid fuel, `TRAIT_CAN_GLIDE`, exact `sqrt(eu/200)` vertical & elytra boost, `MOVE_RESET_FLY_TICKS`, `MOVE_STOP_FALL_FLYING`, `MOVE_NO_SYNC_VELOCITY`, 0-RTT client `LocalPlayer` velocity prediction, `MITD` bar, sharp HUD | `done` | Live verified in Survival (`1000 -> 969 mB` upward flight) |
| 26 | `GraviChestPlate`, `Quantum` & `Rubber` gear | `GraviChestPlate` (`16M` EU, `1024 EU/t`, `V` toggle, flight), `Quantum` 4-piece (`parts/4` immunity + flight + `26.4.1` equipment), `Quantum Sword` (`i32::MAX`), `Rubber`/`Quantum` fall & `fly_into_wall` tanking, `PSU` | `done` | Live verified `Quantum` 3D armor + `Quantum Sword` |
| 27 | `Wax` (`WaxItem`) | Waxing all vanilla & modded/datapack waxables + `minecraft:husbandry/wax_on` | `done` | Wired via `MIT2` `block_transformer_id: "minecraft:honeycomb"` + post-use `wax_on` grant; live verified on `minecraft:copper_block` |
| 28 | `Industrialist` villager | `PoiType` (`forge_hammer`), `VillagerProfession` (`work_toolsmith`), `acquirable_job_site` tag, 5 `TradeSet` levels (23 exact trades), custom villager/zombie-villager textures, `industrialist_gift` loot table | `done` | Wired via `MPOI`/`MVPR` v2 including `set_villager_hero_gift` (`industrialist_gift`); live verified outfit, `Industrialist - Novice` `MerchantScreen`, and gift loot table |
| 29 | Config & `OPEN_CONFIG` screen | 18 server/startup/client options via `marrow.Save` + native config GUI | `done` | Live verified at `1280x720` and `3440x1440` |
| 30 | `/mi` commands | `config` (perm 0), `machines claim_all/dump_stats/build_multiblock`, `pipes clear/add_ghost`, `recipes check_for_conflicts` (perm 4) | `done` | Strict `perm_level >= 4` check |
| 31 | `PortBus` & hopper interop | Dynamic `.PortIo` for item, fluid, and EU<->FE energy (`fe_per_eu=10`, `bidirectional_energy=false`) + outbound pipe/auto-extract | `done` | Live verified with `functionalstorage:oak_1` and `storagedrawers:oak_full_drawers_1` |
| 32 | Worldgen, persistence & networking | 20 Overworld ore features, `MISV` v2 fail-closed save/load (reads v1 & v2, persists `DynRecipe` + `pending_drops` + open-screen crash refund) + `MCP1` remap, fault-safe slot-write rollback, bounded `NetC2s` | `done` | `marrow fuzz` `0` violations / `0` traps at `0.05` and `0.25` fault rates; live verified across save/quit/relaunch |
| 33 | Optional 3rd-party compat | AE2 (18 items, 184 recipes), Create (44), Mekanism (4), GuideME book viewer, KubeJS, FTB Quests/Teams, Argonauts, Almost Unified, Jade, REI/EMI | `n/a` | Standalone Marrow; `guidebook` item itself is registered (300t fuel + spawn/respawn grant) |
