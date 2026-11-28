---
publish: true
created: 2026-10-22T13:06:02.826Z
modified: 2026-11-28T13:02:47.145Z
published: 2026-11-28T13:02:47.145Z
outgoing_links: "[[Mojang.base]]"
---

# 28/11/26

> [!note]- 0xydium 2.0.7
> Added :
>
> - SchemCore export is now built into the 0xydium mod (only needed if you use the SchemCore app)
>   - Start it in a world with /schemcore export, or with the "Export for SchemCore" key (not bound by default: Controls > 0xydium)
>   - When you enter a world, a chat message tells you if your export is missing, out of date or incomplete, with a clickable command
>   - The export never starts on its own. It takes a few minutes, and opening the Esc menu speeds it up
> - The 0xydium mod now requires NeoForge 21.1.268 or newer
>
> Removed :
>
> - The separate "Create: SchemCore" mod (now part of 0xydium)
>   -> If its file is still in your mods folder, delete it: the export built into 0xydium stays off while it is there

> [!note]- Amendments 2.3.1
>
> - improved hotbar slot configs
> - fixed a rendering issue of held torch on neo

> [!note]- AzureLib 3.2.9
> v3.2.9
>
> **Additions**
>
> - Added `AzSpringBone.Builder#maxDeflection(degrees)` to cap how far a spring may turn a bone away from its animated direction in one solve. Defaults to 180 (no cap).
> - Added smooth shading for Bedrock `poly_mesh` geometry. Mesh parts listed in a bone's `azurelib:mesh_parts` with `"shading": "smooth"` now get averaged vertex normals instead of one flat normal per face, so curved meshes (spheres, rings, bearings) are lit with smooth gradients instead of hard bands. Faces only smooth with neighbors in the same part whose angle is within `smooth_angle` (degrees, default 60), so hard edges such as rims stay sharp. Parts set to `"shading": "flat"`, and meshes without `azurelib:mesh_parts`, keep using their exported normals.
>
> **Fixes**
> …

> [!note]- BadOptimizations 3.0.1
> I'm not waiting a week.
>
> Version 3.0.1:
>
> - Ported to 26.4-pre2
> - Marked 26.1-4 jar as compatible with 26.1.1 and 26.1.2 too
> - Marked sky angle caching as incompatible with Citadel in versions 1.20.4 and below
>   - The sky angle caching in newer versions is compatible, but cannot be backported because it mixins into an interface which doesn't work on older forge
> - Fix a bug where specific messages about a config option could be logged even when you manually disabled it
> - Fix a bug where some member variables in mixins would not initialize correctly
>   - This fixes compat with Darker Depths
> - Changed mixin defaultRequire back to 0 to improve compatibility
>   - I changed it to 1 in 3.0.0 to catch mistakes but didn't change it back

> [!note]- Climbable Ropes for Create Aeronautics 2.2.3
> **Changed**
>
> - Bumped Create Aeronautics to 1.3.3 and NeoForge to 21.1.247
>
> **Fixed**
>
> - Fixed corpses, statues, and other copies of a player drawn by other mods mimicking that player's rope-climbing pose

> [!note]- Collective 8.88 neo
>
> - Fixed a rare disconnect caused by entity data changing while being sent to players.
> - Fixed the date stamps of dependent mods using a 12-hour clock.The complete changelog with detailed information about previous versions can be found on my website: >

> [!note]- Complementary Shaders - Reimagined r5.10
> This major update brings a vast amount of new features, with the biggest one being the addition of "Dynamic Colored Lighting" that allows dropped items and a lot of special entities to cast colored lighting. Additionality; r5.10 brings full support for Minecraft 26.4 features like special atmosphere for the Ice Caves, support for remaining 26.3 features, a rework to held lighting, several mod support features, a bunch of new settings, a ton of bug fixes and improvements as usual.
>
> The full list of changes can be found at

> [!note]- Create Aeronautics 1.3.3
>
> - Add Envelope dyeing recipes
>
> - Add config to disable Hot Air rendering
>
> - Disable Hot Air rendering when Iris shaders are active
>
> - Fix the Creative Physics Staff and Plunger Launcher rendering their beams and ropes incorrectly when Iris shaders are active
>
> - Fix the Levitite visual effects rendering incorrectly at some rotations
>
> - Fixed music notification labels
>
> - Blacklist a few "internal" blocks from the wrench rotation menu
>
> - Fix a case where swivel bearings could lose their constraint on reload
>
> - Fix Honey Glue not ignoring explosions and causing lag
>
> - Add server-side distance and item validation to several packets

> [!note]- Create Encased 1.10.1-fix1
> CreateEncased 1.10.1-fix1:
>
> **Bug Fixes**
>
> - Fix Crash when using the Recaser on blocks that doesn't have Facing property
> - Fix missing gearbox recipes,

> [!note]- Create: Coasters Simulated 0.1.6
>
> - Major Improvements to TPS
> - Fixed issue causing several expensive plot scans on all sublevels every tick

> [!note]- Create: Diesel Generators 1.3.16
>
> - Fixed engine throttle not changing the stress capacity
> - Fixed log spam during JEI index creation
> - Fixed copycat dyeing crash
> - Implement the turbocharging burn rate multiplier
> - Cleaned up some code
> - Capped the burner boiler heater ability
> - Configurable oil barrel max length (PR

> [!note]- Create: Factory Controller 1.2.4
> Compatibility:
>
> - Dropped Fluidlogistics (< 1.2.5) compatibility support
> - Fixed re-packaging issue with latest version of FluidLogistics
>
> Bugfixes:
>
> - Fixed import blueprint do not correctly recognize Fluid Factory Gauge from Fluidlogistics
> - Fixed Create Stock Bridge does not properly package items from AE2 storage
> - Fixed arithmetic tube does not correctly handle loop connection when placed from blueprint
> - Fixed compact font number is not correctly align to slot

> [!note]- Create: Hypertubes 0.6.1
> **Minecraft 1.21.1 · NeoForge**
>
> - Improved stability when connecting to servers and while server settings are loading.
> - Improved splitter feedback on long routes. The HUD shows the exit direction and labels forced routes.
> - Smoothed camera turns on vertical paths and transitions at tube entrances and exits.
> - Adjusted travel audio to follow speed and fade out when the ride ends.
> - Restored normal entity hitboxes after travel and improved the handoff to Sable: Ragdolls when a player mounts a ragdoll during a ride.
> - Added the client setting `tubeVisualEffects` for suction particles, acceleration particles, and splitter pulses.

> [!note]- Create: Integrated Farming 1.4.4
> **Update**
>
> - Added Hybrid Aquatic Integration (by @modfixerupper)
> - Updated Confluence: Otherworld Integration (by @Ironnoob73)
> - Updated Hearth and Harvest Integration
> - Updated Starcatcher Integration (by @modfixerupper)

> [!note]- Create: Pocket Sized 0.32.0
> **Dear reader,**
> I am very excited to share the last major "pillar" feature I intend for Pocket Sized v1.0, wearable hats!
> I've spent weeks testing and improving their stability, and I'm finally confident enough to share them with everyone. That said, Hats work very differently from Pocket Sized's existing scaling systems, so please be aware that incompatibilities with other mods are still possible. If ever your Hat or Pocket Case goes missing, I've added a new _Lost & Found_ menu, accessible with command ./pocket recover, to help keep your art safe.
> I'm also working on Ponders and better in-game documentation for Pocket Sized's mechanics. There's a lot to explain, and I know the current documentation isn't where it needs to be yet, so feel free to ask any questions in the meantime.
> …

> [!note]- Create: Radars 5.1.3
>
> - Fix detection issues with RWR & Chaff relating to connected sublevels
> - Fix silhouette outline when another sublevel is connected on large ships

> [!note]- CreativeCore 2.13.56
>
> - Fixed render pose getting reused after tick (very unlikely to occur)

> [!note]- Curios API 9.6.1
> The format is based on Keep a Changelog and this project adheres to Semantic Versioning.
>
> This is a copy of the changelog for the most recent version. For the full version history, go here.
>
> **Changed**
>
> - Refined curio entity parsing for datapacks

> [!note]- DynamicRenderDistance 1.3.2
> **Fixed**
>
> - Minecraft 1.21.11, 26.1.2, 26.2 and 26.3 (all loaders): the HUD no longer disappears while hitboxes (F3+B) or chunk borders (F3+G) are shown, or while a debug screen line is set to stay on screen in the debug options (F3+F6). It now hides only while the debug screen (F3) is open, as before.
>
> **Known behavior**
>
> - A debug screen line set to stay on screen (F3+F6) is drawn in the same top-left corner as the HUD, so the two can overlap. Before, the HUD was hidden in that case.
>
> **Unchanged**
>
> - Minecraft 1.16.5, 1.19.2, 1.20.1 and 1.21.1 never had this issue; their files only carry the new version number.
> - Render distance logic, settings screens, key binds, `/drd`, config file, supported versions, required dependencies and minimum versions are the same as in 1.3.1.
>   …

> [!note]- Easy NPC 7.21.0
>
> - Fixed by keeping the mod data of trade items, like TaCZ guns, and repairing broken trades.
> - Fixed trades from 1.20.1 with custom model data failing to load.
> - Fixed right-click actions not running with an empty hand without Config UI.
> - Fixed a client crash from oversized remote skin images.
> - Fixed modified clients sending unchecked skin URLs to other players.
> - Fixed long attack summaries overlapping "Who does it attack?".
> - Changed right-clicking an NPC without actions while holding a gun to fire the gun.
> - Added Iron's Arms 'n Artifice guns to "Gun Attack" to fix.
> - Added `/easy_npc skin set custom` and a "SET\_SKIN" action to fix.
> - Added sending the server's custom skins to players who do not have them.
> - Added an "OPEN\_INVENTORY\_SCREEN" action to fix.
>   …

> [!note]- Easy NPC: Config UI 7.21.0
> Même changelog que Easy NPC.

> [!note]- Easy NPC: Core 7.21.0
> Même changelog que Easy NPC.

> [!note]- Entity Culling 1.12.2
>
> - Clamp velocity size. Fix Prevents the culling from crashing due to abnormal velocities
> - Improve logging on issues.
> - Make sure (block) entities dynamicly whitelisted are visibles

> [!note]- Euphoria Patches 1.11.2-r5.10
>
> - Added new reflection settings
> - Significantly improved how gamerule advance time is handled for continuous animation, fixing cloud flicker with mods and sudden jumps in vanilla.
> - Fixed compile errors on Mesa
> - Fix smooth world animations at high world day count causing big stutters in clouds

> [!note]- Geckolib 4.9.5
> v4.9.5
>
> - Adjust the buffer swap shielding to be both more aggressive and more concise. Hopefully this helps reduce crashes overall

> [!note]- Iron's Lib 2.4.0
> **Additions**
>
> - Added New Statue Poses
>   - Salute
>   - Scout Salute
>   - Dinnerbone
>   - Him
>   - Dafoe I, II
>   - Mantis
>   - Perched
> - Added Recipe for Patreon Statue
>   - Crafted in Stonecutter from Chiseled Stone Brick
>
> **Changes**
>
> - Improve Statue Pose screen scrolling
>
> **Fixes**
>
> - Fixed long-time servers uptime issue

> [!note]- JeremySeq's Damage Indicator 2.3.1
> Just some bug fixes.
>
> **Bug fixes:**
>
> - fixed crash when loading mod on server (this mod does nothing on the server, this is just in case it is loaded on the server)
> - shift health bar up when nametag is showing
> - Fabric: fixed night config loading issue in certain environments
> - NeoForge: removed unnecessary Architectury API dependency

> [!note]- Just Enough Items (JEI) 19.76.1.483
>
> - Update vendored ColorThief from upstream - mezz

> [!note]- MakeUp - Ultra Fast 9.6a
> **Changes**
>
> - Fixed a rendering issue at the boundary between an out-of-focus area and an in-focus area when using depth of field on certain hardware combinations. Thanks to matteobombelli.
> - Updated the Chinese translation.

> [!note]- MobSpawnController 1.4.2
> **中文**
>
> - 修复铁傀儡、雪傀儡、村民等生物在配置列表中缺少修改入口的问题。现在按实际生物类型识别，也能显示归类到 `MISC` 的模组生物；缓存识别结果和预览实例，并隔离实体创建异常。
> - 为血量、护甲、攻击、速度等常见属性添加原版 HUD 和物品图标，统一图标、文字与输入框的对齐，图标可随资源包变化。
> - 属性列表优先显示原版属性，再显示模组属性；各组内按属性 ID 排序。
>
> **English**
>
> - Fixed missing configuration entries for iron golems, snow golems, villagers, and other mobs. The list now identifies actual mob types, including modded mobs registered as `MISC`, caches classification results and preview instances, and isolates entity construction failures.
> - Added vanilla HUD and item icons for common attributes such as health, armor, attack damage, and movement speed. Icons, labels, and input fields stay aligned, and the icons follow resource packs.
> - Vanilla attributes now appear before modded attributes, with each group sorted by attribute ID.

> [!note]- Moonlight Lib 3.8.5
>
> - more trade fixes
> - fixed an issue with dynamic datapck when adding loot tables

> [!note]- Punchy! Moves 1.0.9b
> **Fixes**
>
> - Fixed Fabric refusing to start with Punchy Moves 1.0.9a ("Punchy! Expressions needs Punchy Moves 1.0.2 or later"). Fabric could not read 1.0.9a as a version number; 1.0.9b can be read. Nothing else changed from 1.0.9a.
>
> **Also in this version, from 1.0.9a**
>
> - Fixed the custom third-person camera shaking by itself when the crosshair rests on the edge of a nearby block (close-range framing no longer toggles on and off).
> - Fixed punching while holding a bow freezing the legs: walking or sprinting while attacking with a bow (without shooting) made the player stand still and slide. The legs now keep the walk and sprint cycle under the punch.
>   …

> [!note]- Reconnectible Chains 2.6.1
> **Fixed**
>
> - Prismatic glow lights on chains could show up as stretched purple stripes instead of animated lights.
> - Glow lights on chains now give off their sparkle particles, matching the colour and particle style set in Snowy Spirit's config.

> [!note]- ShatterLib | OctoLib 0.6.3.3
>
> - Improved config validation logic

> [!note]- Sophisticated Backpacks 3.26.23.2263
> **Fixes**
>
> - Fixed captured mobs overlapping after backpack tier upgrades

> [!note]- Sophisticated Core 1.5.43.2504
> **Fixes**
>
> - Fixed wet sponge smelting failing to fill empty buckets

> [!note]- Sophisticated Item Actions 0.5.20.451
> **Fixes**
>
> - Fixed item highlighting disconnecting around very large storage setups

> [!note]- SuperMartijn642's Core Lib 1.1.26b
> **SuperMartijn642's Core Lib 1.1.26b**
>
> - Fixed `ScreenUtils#withScissor` ignoring model view stack translation
>
> **SuperMartijn642's Core Library 1.1.26a**
>
> - Added z-axis rotation option for variants in `BlockStateGenerator`
> - Added block loaded check when handling `BlockEntityBasePacket`s
>
> **SuperMartijn642's Core Library 1.1.26**
>
> - Added `PlayerProfileCache` for looking up player names, uuids, and skins
> - Added `Teleporter` for handling teleporting entities
> - Added `StackedWidget` to layer multiple widgets and separate interaction between them
> - Added options to set size and position of `ScissorWidget`
> - Added more text styling option to `TextFieldWidget`
> - Fixed `WidgetScreen` not using widget cursor type
> - Fixed widget cursor type not being maintained whilst dragging
>   …

> [!note]- Swinging Lanterns 2.1.1
>
> - Forge 26.3 support
> - Macaw's Lights and Lamps: wall lanterns now swing
> - fixed chains above lanterns losing their water underwater
> - Living Wind: strong wind leans lanterns past 24° again
> - fixed the F9/F10 overlay keys on NeoForge 26.3

> [!note]- The Roads More Travelled \[TRMT] 0.6
> **New Features**
>
> - **Snow erosion.** Walking through snow wears it down and leaves trails.
> - **Speed buff on eroded paths.** Paths at least 2 blocks wide give a small speed bonus (+8 / 16 / 25 %), also on horseback.
> - **Permanent erosion stages toggle.** Prevent specific stages from eroding or de-eroding naturally.
> - **Whitelist mobs can erode.** Mobs you list in `erosionMobWhitelist` will cause erosion. Use with care: it creates a lot of erosion data.
> - **17 new languages** and better translations, thanks to @megatocha.
>
> **New Version Support**
>
> - **Minecraft 26.3 support** (Fabric and NeoForge). Thanks to @kaiguy71 for the 26.3 hints.
>
> **Mod Compat**
>
> - **Via Romana support:** worn paths count as roads for charting and fast travel (1.20.1 and 1.21.1).
>
> **Fixes**
> …

> [!note]- Waystones 21.1.47
>
> - Updated network version; make sure to update both clients and servers
> - Fixed waystone owners to be reset when it is deactivated for them
> - Added `waystone_runes` resource pack definitions to allow overriding rune modal colors in resource packs
> - Added individual waystone runes models to allow for easier resource pack overrides
> - Added a maximum limit of 64 custom groups
> - Removed `fixVanillaTeleportBug` option since its trigger is too broad and interferes with regular entity movement
>   - For waystone-initiated teleports, the Vanilla bug is still circumvented

## Configs

Neoforge Version : `21.1.266` => `21.1.268`

- Added :
  - [Diorama](https://modrinth.com/mod/diorama-map)
  - [Super Resolution](https://modrinth.com/mod/superresolution)
- Removed :
  - [JourneyMap](https://modrinth.com/plugin/journeymap)
  - [JourneyMap Web Map](https://modrinth.com/mod/journeymap-web-map)
  - [JourneyMap Integration](https://modrinth.com/mod/journeymap-integration)
  - [Picture Mode](https://modrinth.com/mod/picture-mode)
