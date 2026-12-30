---
publish: true
created: 2026-10-22T13:06:02.826Z
modified: 2026-12-30T18:10:53.125Z
published: 2026-12-30T18:10:53.125Z
outgoing_links: "[[Mojang.base]]"
---

# 30/12/26

> [!note]- (EMF) Entity Model Features 3.3.17
> - added `swing_progress_right` & `swing_progress_left` animation variables
> - fixed `is_swinging_right_arm` & `is_swinging_left_arm` reporting the wrong arm for offhand swings, or for swings after an offhand item use
> - fixed animations not working on parts referenced by their vanilla names in models with OptiFine part names, e.g. `right_hind_leg` on cows, pigs & sheep
> - fixed baby zombie (& drowned, husk, frostbite) armor being misplaced when the baby model has animations in 26.1+
> - fixed vanilla parts showing through custom copper golem statue models in the running, sitting & star poses
> - fixed `root` animations having no effect on vex & allay models
> - fixed animations jittering during `/tick freeze`
> …

> [!note]- (ETF) Entity Texture Features 7.2.11
> - the config screen search bar is now case insensitive
> - eye textures can now fallback to using the base textures properties if they dont have one themselves
> - fixed random & emissive textures not working for some block entities

> [!note]- AmbientSounds 6.4.1
> - Fixed crash when entering the nether

> [!note]- Amendments 2.3.8
> - fixed many small issues related to cauldron including a minor dupe
> - water dripping into a potion cauldron now dilutes it
> - dye and potion recipes per layer configs now actually work
> - dispensers can pick up lava from cauldrons with an empty bucket
> - lecterns use vanilla packet to open their gui, solves a rare issue
> - ink and quill in the lectern book screen now apply to selected text
> - fixed copper wall lanterns not oxidizing or waxing on neoforge
> - fixed dyeing carpeted stairs and slabs
> - dye bottles give back the glass bottle when used on sheep
> - fixed lectern conflict with Iron's Spellbooks, hoppers now update the lectern with it installed
> - added 26. textures for discs for vanilla backport
> - added jukebox texture for vanilla backport

> [!note]- BadOptimizations 3.0.3
> Version 3.0.3:
> - Fix compat with Puzzles Lib
> - Moved some packages around
> - (26.1-4) Clicking the config button in flatpak on linux will now use `xdg-open` directly due to what I think(?) is a bug in SDL

> [!note]- BaguetteLib 2.0.9
> Fixed a crash when a mod sets a non-player equipment slot (body, saddle or a modded slot) on a player.

> [!note]- Better Beacon Placement 3.8 neo
> - Fixed replaced shulker boxes losing their items and name.
> - Fixed replaced doors and beds dropping twice.The complete changelog with detailed information about previous versions can be found on my website: >

> [!note]- Carry On 2.2.8
> - Fixed a crash when placing or dropping something with mods installed that hook into Carry On's placement code

> [!note]- Collective 9.11 neo
> - Improved compatibility with potential changes in loot viewer mods.(26.1+) Fixed a possible crash with the fake player code.The complete changelog with detailed information about previous versions can be found on my website: >

> [!note]- Connected Glass 1.1.15
> **Connected Glass 1.1.15**
> - Updated Japanese translations (thanks to Abbage230!)
> - Added Brazilian Portuguese translations (thanks to PrincessStellar!)
> - Fixed Scratched Light Gray Stained Glass not being translated in some Spanish translations
> - Fixed missing word in name of Scratched Blue Stained Glass Pane in some Spanish translations
> - Fixed creative tab name not being translated in French, Italian, Russian, and Vietnamese
> - Fixed colored and tinted glass not showing on maps
> - Fixed colored glass and glass panes not working in some recipes from other mods
> - Fixed glass panes missing their side borders next to other blocks
>
> **Connected Glass 1.1.14**
> - Significantly reduced texture atlas size of textures from Connected Glass
> …

> [!note]- Create Deco 2.2.0
> - You can now use Catwalks and Supports to encase Shafts and Pipes!
> - A directional issue with Shipping Containers has been fixed!
> - Some crashes from mod loading timing have been addressed
> - Create's bars can be used to craft catwalks now, not only Deco's
> - Render Type of several blocks has been changed. Hopefully they look better now!
> - Certain parts of the Deco API pertaining to Catwalks and Supports were changed

> [!note]- Create: Cyber Goggles 8.12.2
> - New Crowdin translations by GitHub Action

> [!note]- Create: Deployer API 1.4.0
> Features
> - Connection Brush: a new item that connects gauges, links and blocks without opening any menu. Click the first one, click along the surface to draw the path, then click the one that receives the connection. Left-click removes the last point, Sneak and right-click stops. The brush splashes and drips paint while you draw
> - Links connect directly to each other, without a gauge in between: Redstone Links and Display Links of Create, the links of the addons (`AbstractPanelSupportBehaviour`) and, as senders, levers, buttons, signs and clipboards. The signal strength is kept. A Wrench on the line changes what it carries or removes it
> …

> [!note]- Create: Dragons Plus 1.11.10
> **Update**
>
> - Fluid Hatches now attach to the top and bottom of tanks. Use a wrench to rotate the filter on either face.
> - For automatic recipes that dye eight identical items with one dye, the Mechanical Mixer now uses 125 mB of Dye Fluid per batch of four or 32 mB per single item. JEI shows both sizes.
> - Added missing Deployer waxing recipes, including all nine colors of Quark Corundum. The Deployer keeps its Honeycomb Block. These recipes are enabled by default and can be disabled with `recipe/deploying/waxing`.
> - Bulk Washing can advance unwaxed copper block items by one oxidation stage per pass. Set `recipe/splashing/oxidation` to `true` to enable this feature. It is off by default.
> …

> [!note]- Create: Extra Gauges 2.5.0
> Features
> - Pulse Gauge: decides when a redstone signal is sent, and for how long. Its menu has six modes,,:
>   - Pulse: one input sends a number of signals, with the chosen duration and pause
>   - Clock: repeats while it is powered, or always when nothing is connected
>   - Delay: repeats its input after some time
>   - Latch: switches on or off each time it is powered
>   - Button and Lever: click the gauge itself, Sneak and click to open its menu
> - Linked Analog Lever: a Redstone Link with an Analog Lever, from 0 to 15. Gauges read its strength as a number
> - Mechanical Crafters connected in a shape that is not a rectangle receive the packages of large crafts correctly, each ingredient in its place. Set the width of the gauge to the widest row of the shape
> …

> [!note]- Create: Factory Controller 1.3.1
> Minor Features:
> - Factory Controller block bulb is now translucent and flash if any managed gauge made a request.
> - Show item id in blueprint unknown material item tooltip.
> - Add two client settings to adjust maximum/minimum screen zoom factor.
>
> Changes:
> - Rework sound system, so most sounds can play in remote terminal & ponder scene instead of always in world.
> - Add action hint message in blueprint lib GUI when there is no blueprint saved.
> - Reduce remote terminal model size as entity.
> - Change fluid cap per slot in redstone requester to 90B.
> - Left-Click empty position in connecting mode/state would not leave connecting state now.
> - Hovered component's name would now show in prompt messages during connecting state.
>
> Compatibility:
> …

> [!note]- Create: Integrated Farming 1.4.5b
> **Fix**
>
> - Fixed a startup error when Starcatcher 6.x is installed.

> [!note]- Create: Pipes'n physics 3.4.0
> New
>
> - Redesigned goggle readouts for pipes and valves: the block's own icon, the fluid name in its colour, values lined up in one column, and meters for lift and valve opening
> - Goggle expert mode (client config `goggleExpertMode`): pressure, density and viscosity without sneaking, plus the solver's numbers for the pipe (solved and moved rate, heads, the solver's reason, the last 8 flow readings, network size)
> - Experimental client config `flywheelTankVisualUnderShaders` keeps the GPU tank fluid renderer on under a shader pack; some packs fail to compile it
>
> Fixes
>
> - Create: CROWNS compat improved
> - A relay level with a tank no longer swaps between giving and taking, so the flow settles
> - Pumps drawing from a pool through an open pipe no longer stutter
> …

> [!note]- Create: Pocket Sized 0.50.0
> - Needs Pym 0.8.7 or newer.
>
> **New fluid: Warped Oil!**
>
> - A renewable shrinkray fuel derived from Warped Forest plant matter. You can use it instead of Levitite Blend but it only allows resizing between 1/8x and 1x scale.
> - Grind Twisted Vines, Warped Fungus, Warped Roots, or Warped Root Blocks into new Warped Pulp, then use 4 Warped Pulp in a Mechanical Press with a Heated Basin to extract 100mB Warped Oil from it, and 1 normal Pulp byproduct.
> - Warped Oil can be substituted in instead of water when mixing Levitite Blend for 200% yield.
>
> **Pearlescent Textures**
>
> - Haunt the Subspace Compressor, Shrinkpad, Shrinkray Controls, or Mounted Compression Cannon Base/Barrel to give them a Light-mode texture variant, it does nothing but looks cool.
>
> **Shrinkpad lens**
> …

> [!note]- CreativeCore 2.13.59
> - Added new method to registerField in ConfigHolderDynamic

> [!note]- Cubes Without Borders 5.0.1+1.21.0.
> **Fixes**
>
> - Fixed an issue where `useScaledFramebuffer` could be overwritten by *certain* mods
> - Fixed an issue where the window couldn't enter fullscreen mode on certain macOS systems on Minecraft =26.3 on platforms with async windowing systems *(cough... macOS... cough...)*
> - Fixed an issue where the window couldn't enter fullscreen mode from a maximized state on Minecraft >=26.3
> - Fixed a crash on macOS that could be triggered by enabling `autoHideDock` when `autoHideMenuBar` is disabled
> - Fixed a crash that could be triggered by (accidentally) installing the mod on a NeoForge server
>
> **Miscellaneous**
>
> - (Neo)Forge builds are now automatically marked as client-side-only, just like Fabric builds of the mod

> [!note]- Diorama 0.16.0
> Diorama 0.16.0 supports Minecraft 26.4.1 (Fabric), brings back the web map on dedicated servers, and stops the freeze when you leave a world. The map also draws much faster when the processor does the work.
>
> **Added**
>
> - Minecraft 26.4.1 (Fabric), in the same download as 26.4. Needs Fabric Loader 0.20.1 or newer and Fabric API.
>
> **Changed**
>
> - Drawing map tiles on the processor takes less than half the time it did. That's what a server's web map always uses, and what players get when their graphics card can't draw tiles. The map looks the same.
> - With the map open, a singleplayer world's saved land fills in faster on the graphics card.
> - Small drops on hillsides get a fainter outline, so slopes no longer fill up with black lines. Land already on your map changes as it's redrawn.
> …

> [!note]- Distant Horizons 3.5.0
> **Highlights**
>
> - Upped API version 7.3.0 -> 7.4.0
> - Add MC 26.4.1 support
> - Reduce VRAM usage by \~66%
> 	- Iris requires an update in order to see these savings when using shaders on newer MC versions
> 	- Using Iris on an older MC version will result in these savings not being present for compatibility reasons
> - Increased the max render distance to allow rendering the entire world
> - Added tree, structure, and foliage generation to surface generation
> - Significantly improved surface world gen speed for Minecraft 1.19.2 and newer
> - New BlockID API for shader mods like Iris (needs Iris support)
> - Accurate glass rendering
> - Plant model offsets and connected fences in 1.12.2
>
> **Known Issues**
> - The world gen ETA is extremely inaccurate for Surface generation
>
> **Additions:**
>
> - MC 26.4.1 support
> …

> [!note]- DynamicRenderDistance 1.4.0
> New UI

> [!note]- End's Phantasm 1.4
> Merry Christmas!
>
> This version provides a direct port of End's Phantasm v1.4 from Forge 1.20.1 to Neoforge 1.21.1

> [!note]- Euphoria Patches 1.11.8-r5.10.1
> - Fix the patching breaking in the Modrinth Launcher with Sandboxing enabled.
> - Hopefully fix an issue with torches in the distance
> - If the user used default settings before the update, don't import outdated settings while updating, keep at default

> [!note]- Fancy Toasts | Better Advancements 1.6.1
> `Version 1.6.1`
>
> **Fixes**
>
> - Jade not being hidden when the setting is turned on while the toast is shown (found by rianfalltwilight-lab)
> - Removed and possible NullPointerExceptions during early loading stage (found by rianfalltwilight-lab)
> - Prevented event listeners leaking (found by rianfalltwilight-lab)

> [!note]- Fluid & Foolish 1.0.2
> **Fixes**
> - **Buckets & Lanterns:** Removed animation rotations and translations to prevent upside-down rendering while a proper fix is being investigated.
> - **Torches:** Removed the fallback animation that was stripping animation translations.
> - **Trident & Spear:** Removed the second M1 attack animation as it looked off.
>
> **Improvements**
> - **Lanterns:** Smoothed lantern animations.
>
> **Notes**
> - 1.0.2 is just a **hotfix update** related to animation bug reports, **Fluid and Foolish 1.1 is already on W.I.P** <3

> [!note]- Fresh Animations 1.11.3
> Recommended with Entity Model Features & Entity Texture Features.
>
> ***
> ```78 / 91 mobs complete (26.4)```
>
> **Added Frostbite**
> - same as zombie but with a shiver overlay and some slowed animation cycles
>
> **Changes**
> - edited zombie animation to include shiver overlay for frostbite
> - added "is_frozen" boolean variable to zombie and baby zombie models
> - fixed spider abdomen animation
> - fixed happy ghastling harness scale in 26.4

> [!note]- Fresh Animations: Extensions 1.10.3
> **All Extensions 1.10.3 Includes:**
> - Details Add-on 2.4.2
> - Objects Add-on 2.1.3
> - Quivers Add-on 2.3.1
> - Emissive Add-on 1.7
> - Creeper Edit 2.2
> - Spiders Edit 2.3.1
>
> **Details Add-on 2.4.2:**
> - fixed baby llama in 1.21.1 and earlier
> - fixed baby sheep wool overlay in 1.21.5 to 1.21.11

> [!note]- Fusion (Connected Textures) 1.3.20
> **Fusion 1.3.20**
> - Fixed crash when other mods hold onto models from block model modifiers
> - Fixed block model modifiers using the last matching `default_model_overrides` entry instead of the first
>
> **Fusion 1.3.19**
> - Reduced memory used by `connecting` textures that never connect or always connect
>
> **Fusion 1.3.18.1**
> - Fixed Fusion models returning no quads for item and moving block render types
>
> **Fusion 1.3.18**
> - Fixed composite `rotate` transforms of 180 degrees not being exact
> - Fixed `origin` of composite `rotate` and `scale` transforms being mirrored around the block center
>
> **Fusion 1.3.17**
> - Fixed face `uv` and `force_translucent` textures not being written by model data providers
> - Added `min_version` as an alias for `minimum_version` in the `fusion` pack metadata
> …

> [!note]- ImmediatelyFast 1.6.16
> - Order text render layers as translucent during batching
>   - Fixes text appearing behind translucent backgrounds
>   - Improves performance when rendering see-through text displays
> - Improved compatibility with mods that use custom render buffers
>
> This fix is a deeper change and may fix other graphical issues too. If you notice any new graphical issues, please report them on the issue tracker.

> [!note]- JeremySeq's Damage Indicator 2.4.0
> Added health bars and an in-game config screen.
>
> Features and Improvements:
> - four health bar styles: rounded, flat, minimal, and hearts
> - config screen for customizing and toggling features
>
> I recommend installing **Cloth Config** alongside this mod, and **Mod Menu** for Fabric.
> You will not be able to use the config screen without them.

> [!note]- Lootr 1.11.38.128
> - Properly cherry-pick 70a1fdc24bad696c6c11b2807a3b5ab967b45a06 (659b10fa)
> - Revert "New Crowdin updates" (5b236128)
> - New Crowdin updates (70a1fdc2)
> - No need to do that additional check. (b844e218)
> - Fix tag checker messages and methods. (4053c967)
> - Fix barrel models displaying unopened when open. (b3677e3a)
> - Also extend ITrapdoorTrigger despite deprecation. (cafc2191)
> - Fix built-in data pack name check for TagChecker. (4f56ae0c)
> - Missing else statement in CustomBarrelModel (Fabric) (54607ef5)
> - Remove custom-area-old command. (43b101b8)
> - Tweak type comparison. (a27c4cf8)
> - Adjust formatting, type comparison. (07265028)
> - More tweaks to BaseLootrInfo. (e9cb84f1)
> - Provide default old types in BaseLootrInfo. (c6391dfc)
> - Use new comparison method for update purposes. (dfbd67a0)
> …

> [!note]- MezzConfig 0.7.6
> - Bump version to 0.7.6 - mezz
>   - Build the MezzConfig 26.4 release line against Minecraft 26.4.1 - mezz
>   - Install Java 8 for the Minecraft 1.21.1 Forge smoke test in CI - mezz
>   - Bump version to 0.7.5 - mezz
>   - Support Minecraft 26.4.1 with the 26.4 builds - mezz
>   - Bump version to 0.7.4 - mezz
>   - Fix mezz/JustEnoughItems Accept missing Forge config channels - mezz
>   - Bump version to 0.7.3 - mezz
>   - Update to support Minecraft 26.4 - mezz
>   - Recommend installing MezzConfig as a separate dependency - mezz

> [!note]- MNS - Moog's Nether Structures 3.2.2
> **Added**
> - Now works on Minecraft 26.4 and 26.4.1

> [!note]- MobSpawnController 1.5.1
> **中文**
>
> - 新增生成事件优先级设置，适用于 Forge 1.20.1 和 NeoForge 1.21.1、26.1.2。默认值为 `NORMAL`。
> - 在 NeoForge 1.21.1 上，「无人之境」可能撤销生物生成控制器对自然生成的拦截，导致设为「天空可见性 → 必须不可见」的怪物仍在露天生成。遇到这种情况时，请将优先级改为 `LOW`。
>
> **修改方法**
>
> 1. 安装新版后启动一次游戏或服务器，生成配置文件，然后关闭游戏或服务器。
> 2. 打开 `config/mobspawncontroller/compatibility.properties`。多人游戏请修改服务端文件，单人游戏请修改当前实例的文件。
> 3. 将 `finalizeSpawnPriority=NORMAL` 改为 `finalizeSpawnPriority=LOW`，保存后重新启动。
>
> 可选值按执行顺序为 `HIGHEST`、`HIGH`、`NORMAL`、`LOW`、`LOWEST`。同时使用「通往永恒之门」时建议选 `LOW`，因为 `LOWEST` 可能拦截挑战波次的怪物。
>
> **English**
>
> - Added a configurable spawn event priority for Forge 1.20.1 and NeoForge 1.21.1 and 26.1.2. The default is `NORMAL`.
> …

> [!note]- Moonlight Lib 3.9.12
> - improved text rendering, fixing issues on signs with fonts that made letters widers
> - added some helper method to LOD class & resource sink
> - more sable helper compat

> [!note]- Ore Harvester 2.3 neo
> Fixed ore veins not being harvested when the mod was only installed on the server.The complete changelog with detailed information about previous versions can be found on my website: >

> [!note]- Particular ✨ Reforged 1.6.3
> **Particular Reforged 1.21.1**
>
> - **Ember blocks.** Blocks in `advancedSettings.emberSettings.emberBlocks` that face sideways, like furnaces, bloomeries and ovens from other mods, now spit their embers out of the front like a vanilla furnace instead of out of the top.
> - **Fix.** Tumbling bushes only pick up plants now. Blocks from other mods that are not plants could get picked up and roll around as a tumbling bush.
> - **Rainbows with shaders.** Rainbows are now hidden while a shader pack is on, since shader packs handle the sky themselves and some draw their own rainbow. Turn on `advancedSettings.rainbowSettings.rainbowsWithShaders` to show them anyway. They now come through bright and colorful with packs like Complementary and BSL, but packs like Photon and Bliss still hide them.
> …

> [!note]- Pym 0.8.7
> **Create Big Cannons fix**
>
> - Shrunken cannons now fire like small guns.

> [!note]- Reconnectible Chains 3.0.0
> **Added**
>
> - Added support for Minecraft 26.4.1.

> [!note]- Resourcify 1.8.10
> **Resourcify 1.8.10**
>
> Small hotfix for Resourcify 1.8.9: fixed an issue in Elementa where text that is bold (on GUI scale 5+), italic, or has
> an ascender (like É) is drawn out of bounds and ends up in a random place.
>
> ----------------------------------------------------------------------------------------------------
>
> Looking for a top-notch Minecraft server host? BisectHosting has got you covered! Create your own server
> at bisecthosting.com/diamond and use code **diamond** to get
> 25% of your first month while also supporting me!

> [!note]- Sable 2.0.7
> - Update Veil to 4.6.0
> - Change some stuff about entity  sub-level collision
> - Fix some (maybe) sub-level storage edge cases, potentially causing corruption
> - Fix a previous fix for Create stickers, intended to prevent them from incorrectly persisting their constraint when assembled by Create contraptions
> - Fix chunk attachments in sub-level plots not saving
> - Fix client sub-level plot chunk unloading not firing some events on Fabric
> - Fix an issue with Jade compatibility

> [!note]- Sodium 0.8.15
> Sodium 0.8.15 is a hotfix for fixing version constraints.

> [!note]- Sophisticated Backpacks 3.26.30.2330
> **Features**
> - Updated Chinese (Simplified) translation (Thanks ZHAY10086)

> [!note]- Sophisticated Core 1.5.56.2579
> Même changelog que Sophisticated Backpacks.

> [!note]- SuperMartijn642's Core Lib 1.1.30
> **SuperMartijn642's Core Lib 1.1.30**
> - Fixed `AdvancementGenerator` not finding reward loot tables
> - Fixed load conditions from `AdvancementGenerator` being ignored
> - Fixed crash in `TextFieldWidget` when selection starts left of the visible text
> - Fixed `ModelGenerator$FaceBuilder#emissivity` not having any effect
> - Fixed tooltips in `WidgetScreen` and `WidgetContainerScreen` running off the edge of the screen
> - Fixed energy amounts showing a box instead of a space in some languages
>
> **SuperMartijn642's Core Lib 1.1.29.1**
> - Fixed `StackedWidget` drawing an opaque black background
>
> **SuperMartijn642's Core Lib 1.1.29**
> - Added `CustomBlockEntityRenderer#shouldRenderOffScreen` to let renderers draw when their block is out of view
> …

> [!note]- Swinging Lanterns & More 2.3.0
> - Banners now wave in the wind
> - Supplementaries' candle holders swing where they hang
> - Improved performance
> - Amendments: hanging signs and wall lanterns now swing with Swinging Lanterns physics
> - Fixed Create's moving parts turning invisible

> [!note]- Towers of the Wild Modded 1.1.6
> - Fixed: the tower advancements unlocked as soon as you joined a world. Each one now unlocks only when you reach that tower.

> [!note]- Wavey Capes 1.11.4
> - Add 26.4.x Fabric/NeoForge
> - Expand API for other mods with custom cape logic
> - Don't let the light level decide the normal vector. Fix
> - Add Argentine Spanish translation

## Configs
