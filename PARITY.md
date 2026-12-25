# Modern Industrialization Parity Manifest (`PARITY.md`)

- **Upstream:** `AztechMC/Modern-Industrialization` tag `2.5.14` (`8f085cc9cef82169047c06f5d67c17af0fb42d76`, `MIT AND CC0-1.0`)
- **Port:** `MarrowMC/modernindustrialization` (unofficial standalone Marrow port, Minecraft `26.4.1`, Blood `0.0.22`, resource namespace `modern_industrialization`)
- **Status:** `BLOCKED_ON_CORE` (untagged; do not release `v0.0.1` until all `blocked:*` rows become `done`)
- **Snapshot verified:** `snap-a9c13590` (`marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x32DE21984CBE9946`); `CURRENT.txt` re-checked at `snap-30d416ce`

## Summary Counts

| Category | Upstream `2.5.14` | Ported | Status |
| --- | --- | --- | --- |
| Real blocks (excl. 72 fluid-name dummy blocks) | 234 | 234 | `done` (108 machines, 1 pipe, 8 tanks, 8 barrels, 3 special, 106 static) |
| Items (excl. 18 AE2-only items) | 829 | 829 | `done` (233 block-items + 596 standalone) |
| Fluids (`TBL_FLUID` + `MFLX_NO_BLOCK`) + buckets | 72 | 72 | `done` (all 72 non-placeable, matching `MIFluid.java`) |
| Pipes & cables (excl. 17 AE2 `me_wire`) | 44 | 44 | `done` (17 item, 17 fluid, 10 cables; 3-in-1 block) |
| Vanilla-type recipes (excl. 232 compat-gated) | 872 | 872 | `done` (563 shaped, 200 shapeless, 56 smelting, 52 blasting, 1 smithing) |
| MI machine recipes (23 types) | 1,908 | 1,908 | `done` (+ 56 MI + 110 vanilla smelting = 2,074 CSR rows) |
| Forge Hammer recipes | 181 | 181 | `done` |
| Loot tables | 218 | 218 | `done` (217 blocks + `industrialist_gift`, migrated to `26.4.1`) |
| Advancements | 72 | 72 | `done` (4 `MCRT` custom triggers) |
| Tags (`c`, `minecraft`, `modern_industrialization`) | 488 (+1 POI) | 489 | `done` (+2 drill/chainsaw mineable; POI tag `blocked:GAP-AA-03`) |
| Worldgen ore features | 20 | 20 | `done` (10 stone + 10 deepslate via `HOOK_CHUNK_GEN`) |
| Localizations | 14 (17,962 keys) | 14 (17,964 keys) | `done` (0 em dashes) |
| Keybinds | 2 | 2 | `done` (`toggle_flight` V, `toggle_3x3` Y) |
| Custom sounds (`.ogg`) | 0 | 0 | `done` (uses vanilla `ui.stonecutter.select_recipe`, `block.anvil.use`) |

## Subsystem Parity Table

| # | Surface / Subsystem | Exact Upstream Scope | Status | Notes |
| --- | --- | --- | --- | --- |
| 1 | Static blocks & materials | 106 blocks (ores, deepslate ores, storage/raw blocks, casings, pipe casings, hulls, coils, `fire_clay_bricks`, `fusion_chamber`, `industrial_tnt`, `nuke`) | `done` | Exact `6000` blast resistance on quantum/blastproof/nuclear/iridium; `industrial_tnt`/`nuke` instabreak + `MBLX_IGNITED_BY_LAVA` |
| 2 | Material parts & components | 446 plain items + 10 rarity/template/upgrade items + edible `mixed_ingot_iridium` (20 food, 1.0 sat) | `done` | 14 MI furnace fuels set via `MITX.fuel_burn_ticks` |
| 3 | Fluids & buckets | 72 `MIFluids` (exact RGB, opacity, gas density `-1000`, `eu_per_mb`) + 72 `*_bucket` (`craft_remainder: minecraft:bucket`, colored display name) | `done` | `MFLX_NO_BLOCK` + `textures/block/fluid/*_still.png` |
| 4 | Creative tab | `modern_industrialization:general`, icon `forge_hammer`, all 829 items | `done` | Linked by `id_hash` (multi-mod safe) |
| 5 | Forge Hammer & 4 hammers | `forge_hammer` (4-box `MSH2` shape, 6.0/1200, anvil sound), `iron/steel/diamond/netherite_hammer` (1666/4333/10406/13540 dur), 181 recipes, GUI | `done` | 4-col scrollable grid, shift-craft, refund on close |
| 6 | Single-block crafting machines | 27 machines across 14 families (bronze/steel/electric) | `done` | Exact slot layouts, `active` + `facing` + `hull` (`0..4`) models |
| 7 | Overclocking, upgrades, hulls, modules | `CrafterComponent` exact `getRecipeMaxEu` + `O(1)` `maxEffTicks`, 5 upgrades, 4 hull swaps, `redstone_control_module` (high/low), `overdrive_module`, gunpowder 2x OC, lubricant 25 mB/t | `done` | `@budget(max_heap_allocs: 0)` |
| 8 | Slot locking & auto-extract | Per-slot & lock-all, `[I]`/`[F]` auto-extract, `wrench` output/facing rotation, dynamic output-face overlays | `done` | Live verified with `Electric Macerator` and `Bronze Boiler` |
| 9 | In-place `steel_upgrade` | Bronze -> steel machine/hatch upgrade preserving contents + `used_steel_upgrade` trigger | `done` | Live verified (`Upgrade Like a Boss` advancement) |
| 10 | Single-block special machines | 27 machines: 2 boilers, 3 water pumps, 3 steam turbines, 3 diesel gens, 5 storage units, 8 transformers, `configurable_chest`, `configurable_tank`, `replicator` | `done` | Exact `CableTier` EU (`32/128/1024/8192/128M`, `max_transfer = 8x`) |
| 11 | Special utility blocks | `trash_can` (voids item/fluid/EU), `creative_storage_unit` (infinite all-tier EU) | `done` | `PortBus` registered |
| 12 | Multiblock hatches | 33 hatches (10 item, 10 fluid, 10 energy, 2 nuclear, 1 large tank) | `done` | Linked to controllers on rematch |
| 13 | Multiblock controllers (all 21) | `coke_oven`, `steam_blast_furnace`, `steam_quarry`, `electric_quarry`, `electric_blast_furnace` (2 coils), 4 large boilers, `oil_drilling_rig`, `vacuum_freezer`, `distillation_tower` (1..32), `large_diesel_generator`, `large_steam_turbine`, `heat_exchanger`, `pressurizer`, `implosion_compressor`, `nuclear_reactor` (4 sizes), `large_tank` (75 sizes), `fusion_reactor`, `plasma_turbine` | `done` | Exact `ShapeMatcher.toWorldPos` 4-cardinal rotation + `built_multiblock` `MCRT` |
| 14 | Multiblock hologram preview | Translucent textured `BlockState` preview when holding wrench/hatch | `blocked:GAP-BG2-03` | Red/cyan/green translucent AABB + wireframe + crosshair label work live |
| 15 | Nuclear Reactor 2D simulation & GUI | 15 fuel rods, 3 absorbables, 2 heat exchangers, 4 coolants (`deuterium`/`tritium` `/81`), `MAX_SPLIT=30`, 10-substep heat diffusion, `8192` EU/t boiling, depletion, 2D GUI (`Itm`/`Tmp`/`Flx`) | `done` | `@budget(max_heap_allocs: 0)` with fixed 121-cell buffers |
| 16 | Tanks & Barrels (in-world + `MCP1`) | 8 tanks + 8 barrels (iron..quantum + creative), 3D fluid level (gas from top), 3D barrel item + count, lock, comparator, `MCP1` keep-contents, bundle stack-click, wrench dismantle | `done` | Live verified across save/quit/relaunch |
| 17 | Barrel Creative-mode mining delay | Creative survival-speed mining / `destroyDelay` | `blocked:GAP-ED-01` | Landed in `snap-30d416ce` (`#724`); wire in on resume |
| 18 | `TankItem` 3D fluid-in-icon | Dynamic 3D fluid cuboid inside inventory/held tank icon | `blocked:GAP-MI-04` | 3D tank frame + `MITD` colored fill bar + tooltip work live |
| 19 | Multi-pipe-in-one-block logistics & 3D | 44 pipes/cables, up to 3/block, priority, whitelist/blacklist, 21-slot filter, 4 motor upgrades, `config_card` copy/paste + `set_block_mimic` camouflage, Item/Fluid Pipe GUI, break drops all 3 + upgrades | `done` | Live verified 3-in-1 block + `PortBus` co-load |
| 20 | `PipeBlock` dynamic `VoxelShape` & pick-block | Per-position up-to-21-AABB outline/collision/raycast + sub-pipe `getCloneItemStack` | `blocked:GAP-MI-01` | Currently uses enclosing `3..13` px box + Blood sub-part picker |
| 21 | Dynamic `Furnace` smelting lookup | `RecipeConversions.ofSmelting` for arbitrary modded/datapack smelting | `blocked:GAP-ART-06` | Landed in `snap-30d416ce` (`#713`, `match_cooking`); 56 MI + 110 vanilla rows work now |
| 22 | `RecipeConversions` stonecutter & compostable | `ofStonecutting` (`cutting_machine`) and `ofCompostable` (`centrifuge` -> `plant_oil`) | `blocked:GAP-MI-03` | Needs `match_stonecutting` + `item_compost_chance_bps` |
| 23 | Dynamic `COOKING_FUEL` burn-time query | Arbitrary third-party/datapack fuels in boilers, `steam_mining_drill`, tooltips | `blocked:GAP-MA-04` | 14 MI + 24 core vanilla fuels work now |
| 24 | `Steam Mining Drill` & `Diesel` tools | Water/fuel `MCP1`, stack-click fueling, `Y` 3x3 toggle, 3x3 break, Silk/Fortune toggle, `MITD` bars | `blocked:GAP-JDT-07,GAP-MI-02,GAP-SW-07` | Core 3x3/fuel/toggles work; dynamic vanilla-block speed, `NO_BREAK_RESET`, and anvil rename-only blocked |
| 25 | `Diesel Jetpack` | `V` toggle, `MCP1` fluid fuel, `TRAIT_CAN_GLIDE`, thrust, `MITD` bar, sharp HUD, `26.4.1` equipment | `blocked:GAP-IJ-02` | Needs `MOVE_RESET_FLY_TICKS` + client velocity prediction |
| 26 | `GraviChestPlate`, `Quantum` & `Rubber` gear | `GraviChestPlate` (`16M` EU, `1024 EU/t`, `V` toggle, flight), `Quantum` 4-piece (`parts/4` immunity + flight + `26.4.1` equipment), `Quantum Sword` (`i32::MAX`), `Rubber`/`Quantum` fall & `fly_into_wall` tanking, `PSU` | `done` | Live verified `Quantum` 3D armor + `Quantum Sword` |
| 27 | `Wax` (`WaxItem`) | Waxing copper blocks + `minecraft:husbandry/wax_on` | `blocked:GAP-MA-01` | Vanilla `minecraft:*copper*` works; modded `BLOCK_TRANSFORMER` blocked |
| 28 | `Industrialist` villager | `PoiType` (`forge_hammer`), `VillagerProfession`, 5 trade levels, `raid_hero_gifts` | `blocked:GAP-AA-03` | Textures & `industrialist_gift` loot table migrated; POI tag held back |
| 29 | Config & `OPEN_CONFIG` screen | 18 server/startup/client options via `marrow.Save` + native config GUI | `done` | Live verified at 720p & 3440x1440 |
| 30 | `/mi` commands | `config` (perm 0), `machines claim_all/dump_stats/build_multiblock`, `pipes clear/add_ghost`, `recipes check_for_conflicts` (perm 4) | `done` | Strict `perm_level >= 4` check |
| 31 | `PortBus` & hopper interop | Dynamic `.PortIo` for item, fluid, and EU<->FE energy (`fe_per_eu=10`, `bidirectional_energy=false`) + outbound pipe/auto-extract | `done` | Live verified with `functionalstorage:oak_1` |
| 32 | Worldgen, persistence & networking | 20 Overworld ore features, `MISV` v1 fail-closed save/load + `MCP1` remap, bounded `NetC2s` | `done` | Live verified across save/quit/relaunch |
| 33 | Optional 3rd-party compat | AE2 (18 items, 184 recipes), Create (44), Mekanism (4), GuideME book viewer, KubeJS, FTB Quests/Teams, Argonauts, Almost Unified, Jade, REI/EMI | `n/a` | Standalone Marrow; `guidebook` item itself is registered (300t fuel + spawn/respawn grant) |
