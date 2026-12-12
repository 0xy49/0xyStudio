---
publish: true
created: 2026-10-22T13:06:02.826Z
modified: 2026-12-12T12:04:30.612Z
published: 2026-12-12T12:04:30.612Z
outgoing_links: "[[Mojang.base]]"
---

# 12/12/26

> [!note]- (EMF) Entity Model Features 3.3.16
> - updated to 26.4
> - added support for sodium vertex buffer writing with custom model cubes

> [!note]- (ETF) Entity Texture Features 7.2.9
> - added 26.4 support
> - improved the `blocks` property consistency while an entity is jumping or stepping down a block (used to read 'air' momentarily)

> [!note]- 3D Skin Layers 1.12.0
> - Added experimental 26.4 Fabric and NeoForge support
> - Fix? 3D Skin Layers Don't Render on Some Skulls
>
> The 26.4 version needs some janky workarounds to access the skin texture. It might not work as well with other mods as before. Please report any issues where the skin stays 2d. As a byproduct, I might have fixed the player heads not always correctly loading their 3d layers. Same here, please provide feedback if this still happens or not.

> [!note]- AmbientSounds 6.3.12
> - Made airpocketscanner not create a new thread, but use an executor
> - Fixed airpocketscanner running into rare crashes

> [!note]- Balm 21.0.68
> - API: Fixed `BalmFluidStorage#extract` not correctly recording snapshot before draining tank

> [!note]- Collective 8.95 neo
> - Added functions for easier compatibility with modded equipment slots.
> - Added Death Backup translations.The complete changelog with detailed information about previous versions can be found on my website: >

> [!note]- Colorwheel 1.3.3
> - Fixed a mixin issue with Emberlens
> The instancing backend requires Emberlens >= 1.8.13
> - Fixed contraptions not rendering when using the indirect backend with the Vista mod
> - Fallback mode is now enabled by default
> The mod will now attempt to make shaderpacks without Colorwheel support compatible.

> [!note]- Complementary Shaders - Reimagined r5.10.1
> This major update brings a vast amount of new features, with the biggest one being the addition of "Dynamic Colored Lighting" that allows dropped items and a lot of special entities to cast colored lighting. Additionality; r5.10 brings full support for Minecraft 26.4 features like special atmosphere for the Ice Caves, support for remaining 26.3 features, a rework to held lighting, several mod support features, a bunch of new settings, a ton of bug fixes and improvements as usual.
>
> The full list of changes can be found at

> [!note]- Create: Assembly Animations 2.1.0
> **Added**
>
> - new animation: Copycat, every block turns into an empty copycat and back
> - resource pack animations can hide blocks with `hide` in their json
>
> **Fixed**
>
> - fixed sounds at the very end of an animation not playing at high speed
> - fixed a resource pack animation never ending when its duration formula gives no number
> - fixed effects of resource pack animations mixing up a value with a drawing field of the same name

> [!note]- Create: Cyber Goggles 8.11.0
> - Add item tooltip blacklist
> - Fix missing rendering of entity-rendered blocks in the GUI
> - Update flexconfig to 0.5.0

> [!note]- Create: Pocket Sized 0.40.8
> - Needs Pym 0.8.5 or newer.
>
> **New**
>
> - Compressed Casing & Pearlescent Casing blocks which can't be targeted by shrinkrays, but will scale if acquired indirectly.
> - Added many Compression Cannon, Subspace Compressor, and shrinking/growing sound effects.
> - New Weld Snap Resolution keybind (unbound): hold it and scroll to snap welds to cells differently.
> - Drinking milk resets your size.
> - Sable Ragdolls support
> - Looking through the Magnifying Glass now outlines tiny sublevels and entities and items 1/16x smaller than you.
> - Oh and you can grow the moon now thats cool.

> [!note]- Create: Sound of Steam 0.9.2.2
> 1.21.1-specific patch
>
> **Changes**
>
> - Removed the brass reed item; brass nuggets are now used in recipes instead
> - Goggles now show pitch information when looking anywhere on a pipe, not just the base
> - Added an incompatibility warning for Raise Sound Limit Simplified and PM's Weather to prevent a crash due to conflicting mixins
>
> **Bugfixes**
>
> - Fixed bug/crash when placing pipes on fluid tanks,
> - Schematicannons are now able to place entire pipes

> [!note]- CreativeCore 2.13.58
> - Added CheckedList
> - Added previous method to ICreativeRegistry

> [!note]- Diorama 0.13.0
> Diorama 0.13.0 adds map backups, server waypoints, shared map drawings, Face to turn toward a waypoint, a day and night button on the full map, a Teleportation setting, and server addresses that share one map. It also fixes missing map tiles after Save & Quit and holes in shared maps on servers.
>
> **Added**
>
> - Map backups: **Export** on a map's row in the Maps screen saves the map to one `.zip` with the waypoint folders you pick. **Import** adds a backup as a new map, or replaces the map in use after a second click.
> - Server waypoints: operators place waypoints every Diorama player on the server sees with `/diorama-server waypoint add ` (and `remove`, `list`). They show in a read-only Server folder that players can hide. The old `/diorama-web marker` commands now point to these.
> …

> [!note]- Distant Horizons 3.4.1
> **Highlights**
>
> - Add MC 26.4 support
> - Improve LOD loading speed
> - Improve LOD loading speed when zooming in
>
> **Additions:**
>
> - MC 26.4 support
>
> **Improvements:**
>
> - Improve chunk -> LOD building performance for BigGlobe worlds
> - Optimize render loading
> - Reworked zoom and LOD render load priority
> 	- LODs will now start loading directly where the camera is looking
>
> **Changes:**
>
> - Updated ZStd library 1.5 -> 1.6
>
> **Bug Fixes:**
>
> - Fix corrupted LOD data not being deleted
>
> **Removals:**
>
> - Remove raw OpenGL rendering for MC 26.4
> 	- All older MC versions still have raw OpenGL rendering
> 	- This is in preparation for MC moving fully to Vulkan

> [!note]- Entity Culling 1.12.3
> - Add 26.4 Fabric/NeoForge
> - Fix unbound keybinds toggling culling
> - Add API for mods that need to temporarily toggle off culling

> [!note]- Essential Mod 1.5.3
> **Minecraft 26.4 Support**
> Essential now supports Minecraft 26.4 on Fabric.
>
> **Other Improvements**
> - Improved scrolling in Essential menus and made it consistent across Minecraft versions
>
> **Bug Fixes**
> - Fixed Mojang capes being removed when selecting an Essential cape
> - Fixed resource packs that use overlays not appearing in the host panel
> - Fixed the "Cheats" setting in the Essential world host panel not syncing with Minecraft's "Allow Commands" setting
> - Fixed stopping hosting a world sometimes failing while other players are connected
> - Fixed world invite notifications not appearing while in a world
> - Fixed the "Refresh session" and "Add Account" buttons not appearing on the "Invalid Session" screen on Minecraft 1.21 and above
> …

> [!note]- Euphoria Patches 1.11.7-r5.10.1
> - Fix using WindLink with Colorwheel together breaking the sampler limit on all devices and causing colorwheel programs to break.

> [!note]- Extreme sound muffler 4.07
> Fixed sliders being able to change while the new anchor screen was open.

> [!note]- Fragmentum 5.6.0
> - Added the Entity Attribute Modification API
> - Fixed the server remaining in memory after shutdown
> - Fixed incorrect AT registration on Forge

> [!note]- Fresh Animations: Extensions 1.10.2
> **All Extensions 1.10.2 Includes:**
> - Details Add-on 2.4.1
> - Objects Add-on 2.1.3
> - Quivers Add-on 2.3.1
> - Emissive Add-on 1.7
> - Creeper Edit 2.2
> - Spiders Edit 2.3.1
>
> **Details Add-on 2.4.1:**
> - fixed zombie villager head animations in 1.21.1 and earlier
> - fixed baby zombie villager
> - tweaked zombie villager model
>
> **Quivers Add-on 2.3.1:**
> - fixed head animations in 1.21.1 and earlier

> [!note]- Fusion (Connected Textures) 1.3.17
> **Fusion 1.3.17**
> - Fixed face `uv` and `force_translucent` textures not being written by model data providers
> - Added `min_version` as an alias for `minimum_version` in the `fusion` pack metadata
> - Fixed `light_emission` not applying to model elements and faces
> - Fixed scrolling textures with loop type `reverse` showing the wrong frames when scrolling back
> - Fixed `PropertyStore#getProperty` crashing when a property was only set without a context
> - Fixed `scrolling` texture type ignoring `emissive`, `render_type` and `tinting`
> - Fixed `potion` item predicate error message asking for property `enchantment`
> - Fixed connecting textures sometimes showing wrong tiles when chunks are built on multiple threads
> …

> [!note]- Iceberg 1.3.3
> Compatibility with Sodium 0.8.14 and newer.
> Item stacks with count over 99 no longer crash the game in certain circumstances.

> [!note]- Item Zoomer 2.4.0
> - Added beta support for Minecraft 26.4;
> - Changed the default toggle shortcut to Ctrl + Z with a configurable modifier key;
> - Added auto-scaling for tall item tooltips (thanks to Vadyanik for the PR);
> - Added an option to hide zoom while holding an item (thanks to PlayerMaker9 for the suggestion);
> - Improved support for modded container screens (thanks to SteaSteaStea for the suggestion);
> - Other minor improvements.

> [!note]- LambDynamicLights - Dynamic Lights 4.8.12
> - Notice: this is the End-of-Life update for LambDynamicLights on Minecraft 1.21.
> - Backported some changes:
>   - Fix light sources not being properly cleaned up when turning off dynamic lighting.
>
> [SpruceUI]:  "SpruceUI page"
> [pridelib]:  "Pridelib page"
> [Yumi Commons]:  "Yumi Commons page"
> [Yumi Minecraft Libraries: Foundation]:  "Yumi Minecraft Foundation Library page"
> [Sodium]:  "Sodium Modrinth page"
> [Canvas Renderer]:  "Canvas Renderer CurseForge page"
> []:

> [!note]- Loot Journal: Pickup Notifier 7.1.0
> - Loot Journal can now optionally be installed on a **server**. Players then see the exact number of items they picked up, even when only part of a stack fits into their inventory. Without the mod on the server, everything works as before
> - Added **backpack support** (Forge and NeoForge): items that go straight into a backpack from another mod are now shown too
> - Added a server config to turn either of these off
> - Added the **Ignore Server Pickups** client option, in case a pickup is ever shown twice
> - **API:** `LootJournalApi.sendItemPicked` has a new optional `sourceEntityId` parameter, which prevents a duplicate notification when the same pickup is also reported by vanilla
> - The pickup network packet has changed, so the client and server must run the **same Loot Journal version**

> [!note]- MezzConfig 0.7.3
> - Bump version to 0.7.3 - mezz
>   - Update to support Minecraft 26.4 - mezz
>   - Recommend installing MezzConfig as a separate dependency - mezz
>   - Bump version to 0.7.2 - mezz
>   - Fix Add launcher metadata to NeoForge standalone jars - mezz
>   - Bump version to 0.7.1 - mezz
>   - Resolve API baselines from released artifacts - mezz
>   - Expose stable config serializer value types - mezz
>   - Expose config description localization keys - mezz
>   - Expose immutable sorting snapshots - mezz

> [!note]- MobSpawnController 1.5.0
> **中文**
>
> - 新增按生物类型保存的「行为」页，支持 1.20.1 的 Forge 和 Fabric，以及 1.21.1、26.1.2 的 NeoForge 和 Fabric。默认不改变生物行为；管理员可以单独限制地形破坏、拾取、死亡掉落等行为。
> - 新增专有行为开关，例如末影人搬方块、史莱姆死亡分裂、僵尸召援、农民收割补种、雪傀儡留下雪层、鸡自然下蛋。
> - 1.20.1 的 Forge 和 Fabric 均新增生物尺寸属性，用于调整模型、碰撞箱和视线高度。1.21.1 和 26.1.2 继续使用 Minecraft 原生尺寸属性。
> - 生物列表新增按是否配置生成来源规则筛选的选项，并改进筛选下拉菜单的滚动和鼠标操作。
> - 第三方模组若自行修改方块或实现其他自定义行为，可能绕过相应限制，需要单独适配。建议服务器与管理客户端使用相同版本的模组。
>
> **English**
>
> - Added a Behavior tab with settings saved per mob type. It is available on Forge and Fabric for 1.20.1, and on NeoForge and Fabric for 1.21.1 and 26.1.2. Behavior stays unchanged unless an operator restricts actions such as terrain damage, item pickup, or death drops.
> …

> [!note]- Moonlight Lib 3.9.5
> minor config screen fixes

> [!note]- Not Enough Recipe Book (NERB) 0.6.2.1
> - Fixed compatibility with Too Many Recipe Viewers

> [!note]- Packed Packs 2.5.0
> - Added recall widget for unlocked folder entries.
> - Added archive profile button, which replaces the delete button when in dev mode
>
>     - The archive button marks the profile as inactive, practically deleting it without deleting the file.
>     - **Note**: Mod pack devs that want to remove profiles in user's configs still need to include the archived profile
>       file on updates.
> - Fixed swap folder actions "unlocked folders only" also applying to locked subfolders
> - Fixed duplicate polytone button (26.1 and above)
> - Fixed crash when reading empty json configs
> - Fixed hide incompatible button consuming clicks even when the ribbon is collapsed.
>
> **Packed Packs API**
>
> - Added scoped event buses to `InitializeEvent.Pre`.
> …

> [!note]- Particular Reforged 1.6.2
> **Particular Reforged 1.21.1**
>
> - **Temperature mods.** With Cold Sweat, Tough As Nails or TerraFirmaCraft installed, cold breath follows that mod's temperature where the player or mob is, instead of only checking whether the biome is cold enough to snow.
> - **Ember blocks.** New `advancedSettings.emberSettings.emberBlocks` list makes more blocks give off campfire embers. It accepts block ids and `#tags`, and blocks with a lit state only give off embers while lit.
> - **Fix.** Rainbows now show up properly with shader packs instead of rendering dark or not at all. With a shader pack active they go through the textured sky layer that packs keep for custom skyboxes, and their light is added to the sky instead of blended over it.
> …

> [!note]- Physics Mod 3.0.37
> - Fixed snow particles not getting displayed

> [!note]- Punchy! 3.2c
> **Punchy v3.2c**
>
> - General fixes.
> - New features for pack creators.

> [!note]- Resourcify 1.8.8
> **Resourcify 1.8.8**
>
> Please make sure to report any bugs and/or visual anomalies
> on Resourcify's GitHub or in
> the Discord.
>
> - Ported to 26.4 Fabric
> - Updated MineMark:
>     - Fixed a crash in case of invalid HTML tables
>     - Errors while rendering Markdown will now display the error instead of crashing the game
> - Fixed a shutdown watchdog report when exiting the game right after downloading a pack
>
> - Massively improved speed of uploading images to the GPU, while also offloading more to a background thread, this will
>   reduce stuttering when loading new images, or when loading GIF frames
> - Images now receive their size earlier, reducing content shift when loading a page
> - Images in expendable section summaries will now show next to the text in a separate column, matching Modrinth
> …

> [!note]- Sophisticated Backpacks 3.26.27.2292
> **Fixes**
> - Fixed the backpack keybind failing to place backpack with sleeping bag on some surfaces

> [!note]- Sophisticated Core 1.5.49.2524
> **Fixes**
> - Fixed Magnet Upgrades undercounting XP from merged orbs
> - Fixed EMI tooltip errors when hovering over backpack and storage upgrade recipes
> - Fixed EMI listing the same crafting recipe multiple times

> [!note]- Sound Physics Remastered 1.5.5
> - Fixed lag caused by profiler

> [!note]- SuperMartijn642's Core Lib 1.1.27
> **SuperMartijn642's Core Lib 1.1.27**
> - Fixed `Teleporter#includeMount` not leaving other passengers of the mount behind
> - Fixed `Teleporter` not applying target yaw to non-player entities in the same dimension
> - Fixed passengers getting dismounted by `Teleporter` when teleporting their vehicle fails
>
> **SuperMartijn642's Core Lib 1.1.26b**
> - Fixed `ScreenUtils#withScissor` ignoring model view stack translation
>
> **SuperMartijn642's Core Library 1.1.26a**
> - Added z-axis rotation option for variants in `BlockStateGenerator`
> - Added block loaded check when handling `BlockEntityBasePacket`s
>
> **SuperMartijn642's Core Library 1.1.26**
> - Added `PlayerProfileCache` for looking up player names, uuids, and skins
> - Added `Teleporter` for handling teleporting entities
> …

> [!note]- Swinging Lanterns 2.1.3
> - Added 26.4 support

> [!note]- Unique Dark 2.10.1
> - Fixed the pack not loading on 26.4

> [!note]- Waystones 21.1.48
> - Fixed async chunk loads on teleport not actually being async
> - Removed deepslate shard recipe since it has no use

> [!note]- MES - Moog's End Structures 2.2.1
> **Added**
> - Now works on Minecraft 26.4

> [!note]- MMR - Moog's Mineshafts Reimagined 1.2.1
> Même changelog que MES - Moog's End Structures.

> [!note]- MMV - Moog's Missing Villages 2.3.1
> Même changelog que MES - Moog's End Structures.

> [!note]- MNS - Moog's Nether Structures 3.2.1
> **Fixed**
> - The Hanging Spire advancement works again on Forge 1.21.9 and 1.21.10

> [!note]- Moog's Structure Lib (moogs_structures) 4.1.1
> **Added**
> - Now works on Minecraft 26.4, with Fabric and NeoForge

> [!note]- MSS - Moog's Soaring Structures 2.3.1
> Même changelog que MES - Moog's End Structures.

> [!note]- MTR - Moog's Temples Reimagined 2.1.1
> **Added**
> - Now works on Minecraft 26.4
>
> **Changed**
> - The stronghold's end portal now starts with a few eyes of ender already in it, like vanilla's

> [!note]- MVS - Moog's Voyager Structures 5.2.1
> Même changelog que MES - Moog's End Structures.

> [!note]- Towers of the Wild Modded 1.1.1
> - Ice towers no longer spawn in ocean biomes. Cold and frozen oceans used to count as cold, so ice towers could float on water. Taiga, snowy plains, and other cold land biomes still get ice towers. Only newly generated terrain is affected.

## Configs
