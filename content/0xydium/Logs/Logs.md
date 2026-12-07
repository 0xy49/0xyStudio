---
publish: true
created: 2026-10-22T13:06:02.826Z
modified: 2026-12-03T18:46:29.693Z
published: 2026-12-03T18:46:29.693Z
outgoing_links: "[[Mojang.base]]"
---

# 03/12/26

> [!note]- [EMF] Entity Model Features 3.3.15
> - fixed vanilla parts, not declared in the jem file, not rendering in 3.3.13

> [!note]- [ETF] Entity Texture Features 7.2.8
> - readded original Forge support for 26.x
> - fixed a skin feature tool crash
> - fixed crash with older skin shuffle versions e.g. 1.21.1 (just the crash, some functionality of skin shuffle might be broken)
> - fixed a memory leak with amendments skull piles
> - fixed the skin transparency settings breaking old 64x32 "Notch" format skin transparency
> - improved player skin feature loading
> - fixed nbt property list indexes e.g. `nbt.1.HandItems.0.id` not reading into the indexed element, or not working as the final instruction
> - fixed nbt property read failures being retried and logged every frame
> - fixed random & emissive paintings in 1.21.9+
> - fixed non-english text in .properties files
> - fixed the `name` property breaking with color formatting
> …

> [!note]- Amendments 2.3.4
> - improved hotbar features compatibility & added new configs

> [!note]- AzureLib 3.2.10
> v3.2.10
>
> **Additions**
> - Added solid and platform colliders for bone hitboxes. `AzHitbox.Builder#platform()` makes a hitbox something entities can stand on from above and pass through from below or the sides (like the Happy Ghast), and `AzHitbox.Builder#solid()` makes it block movement from every side. Entities standing on a collider are carried and turned with it when it moves, so animated lifts, elevators, turntables and moving platforms work. Sneaking stops players at a collider's edge, and players standing on one are not kicked for flying.
> …

> [!note]- Controlling 19.0.7
> - Fix release - Jared
> - Fix being unable to set modifier keys in some instances. - Jared

> [!note]- Create Propulsion: Simulated 2.1
> - Activation Link GUI fixes
> - Remove hard-coded lava configs
> - Lidar relay interaction fix
> - Fuel property safeguards
> - Lowered minimal sable and aero requirements

> [!note]- Create: Connected 1.3.4
> **NOTE: Create: Connected 1.2.0 contains breaking changes for dependents**
>
> - Mod registrations moved to `registries` package
>
> Check out the detailed changelog at

> [!note]- Create: Deployer API 1.1.0
> Changes
> - Fixed a client crash (`NoClassDefFoundError: dev/ryanhcode/sable/sublevel/SubLevel`) when gauge connections render without Sable installed
> - Bundles Compat Manager 1.0.10, which fixes a startup crash with mods built against Compat Manager 1.0.4 or older
> - Our libraries are now required within their major version (Compat Manager 1.x, Constants Manager 1.x), so a future 2.0 bundled by another mod gives a clear error instead of a crash
> - Gauges update their targets through a queue instead of a recursive call: a gauge notified several times before it updates updates once, and long chains no longer risk a stack overflow. Targets are still updated within the same tick
> …

> [!note]- Create: Extra Gauges 2.2.0
> Features
> - Works together with Create: Factory Logistics 1.6.1 or newer, including String Gauge address rewriting on packagers
> - ValueEditBox implementation
> - Passive Gauges open the item selection screen like factory gauges, and show "New factory task" while no item is set
> - Block entity type alias `linked_lever` for `linked_control`
>
> Performance
> - Logic, String, Counter and Comparator Gauges no longer notify their outputs twice for the same change
> - String Gauges cache their regular expressions, Expression Gauges reuse the compiled expression and number format
>
> Fixes
> - Expression and String Gauges cut off their initial value
> - Gauges don't save their settings when saved into schematics. Connections between gauges are still not kept by schematics
> …

> [!note]- Create: Pipes'n physics 3.3.0
> Fixes
>
> - Pumps now push into hoses and docking connectors,
> - Empty deep tanks no longer fill faster than shallow ones
> - Pumps can't deliver past their reach
> - Vertical pipes fill fully on the way up instead of streaming through half-empty
> - Sideways open pipes drain pools and lakes without a pump
> - Fixed a crash without Sable Companion,
> - Fixed a crash before the server config loads
> - Fluid no longer sloshes back and forth between tanks forever
>
> Changes
>
> - Tank levels now match what Create draws inside the tank
> - Short tanks fill and empty a little slower
> - Tanks that are nearly level may stop slightly short of level
>
> Stability
>
> - A pipe network that errors is paused with its fluid kept, instead of crashing the server
> …

> [!note]- CreativeCore 2.13.57
> - Fixed decimal counter not applying decimal format correctly

> [!note]- Essential Mod 1.5.2.1
> **Bug Fixes**
> - Fixed the game crashing when hovering over a specific row of pixels in the Wardrobe on Minecraft 26.2 and above
> - Fixed the game crashing when creating a new world after hovering over the player preview in the Wardrobe on Minecraft 26.3
> - Fixed screenshots failing to be captured after hovering over the player preview in the Wardrobe on Minecraft 26.3

> [!note]- Fancy Toasts | Better Advancements 1.6.0
> `Version 1.6.0`
>
> **Features**
>
> - Ability to change duration of toast being displayed on the screen x0.5 - x5.0 (suggested by AGOAwakened)
>
> **Fixes**
>
> - Removed paragraphs incorrectly (to prevent Icons resource pack overlaps) when used with legacy text formatting (found by 7bbbbbbb)
> - Unsubtitled sounds being muffled when used with mods for physics based sound system (found by 7bbbbbbb)
>
> **Adjustments**
>
> - Moved back to system based on wall-clock instead of tick based for animations, allowing finer control over timings and changing duration dynamically

> [!note]- Fragmentum 5.5.0
> - Added the Item Data Container API to unify NBT (1.20.1) and Data Components (1.21.1+) handling
> - Added a new Config Screen DSL with YACL as the default backend
> - Added label support to `ConfigGroupBuilder`
> - Added `dropdownStringOption` to `ConfigScreenFactory`
> - Added ATW Color conversion helpers
> - Fixed an incorrect icon displayed for the Fragmentum Layer
> - Minor improvements and bug fixes

> [!note]- Geckolib 4.9.6
> v4.9.6
>
> - Fix Molang expressions evaluating rotation incorrectly as expressions
> - Re-added dummy fields into GeoModel so old mixins stop crashing - they don't do anything though

> [!note]- Just Enough Items (JEI) 19.76.1.484
> - Fix clip smooth-scrolling ingredient grids correctly - mezz

> [!note]- Kiwi ð¥ 15.8.9
> - fix: crash on startup (close

> [!note]- Loot Journal: Pickup Notifier 7.0.0
> - Migrated to Stonecutter + Kotlin, merging the 1.20.1 and 1.21.1 codebases into a unified codebase. **Both versions will now receive updates simultaneously**
> - Added a **public API**: other mods can now send item and XP pickups to the player from the server, or show them on the client
> - Reworked the **theme format**. Each theme is now a single file with a base style and conditional rules, replacing the separate `themes` and `styles` folders. Theme variables now also support numbers. **Resource packs with custom themes must be updated**
> - Improved pickup sound overrides. They can now be fully disabled to fall back to vanilla behavior, and the sound pitch variance can be configured. Default volume and pitch values have also been adjusted to match vanilla.
> …

> [!note]- MobSpawnController 1.4.3
> **中文**
>
> - 原版生成和额外生成新增「至少未休息天数」条件。
> - 服务器未安装兼容版本时，打开配置界面会显示提示。
> - 修复 Minecraft 26.1.2（Fabric、NeoForge）的生物列表显示、生成来源判定和旧装备方案兼容问题。
>
> **English**
>
> - Added a minimum time since the player last rested as a condition for vanilla and extra spawning.
> - Opening the configuration screen now shows a message if the server lacks a compatible version.
> - Fixed mob list rendering, spawn-source detection, and legacy loadouts on Minecraft 26.1.2 (Fabric and NeoForge).

> [!note]- Moonlight Lib 3.9.2
> - hotfix, fixes a recent server only crash

> [!note]- Sophisticated Core 1.5.44.2506
> **Fixes**
> - Fixed recipe viewer exclusions around storage controls

> [!note]- Swinging Lanterns 2.1.2
> - Added embeddium support

## Configs
