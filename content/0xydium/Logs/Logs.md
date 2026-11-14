---
publish: true
created: 2026-10-22T13:06:02.826Z
modified: 2026-11-14T17:25:06.664Z
published: 2026-11-14T17:25:06.664Z
outgoing_links: "[[Mojang.base]]"
---

# 14/11/26

> [!note]- 0xydium 2.0.6
> Added :
>
> - Pocket Factory: a private pocket dimension with a plot of your own for your machines and builds
> - Place your Pocket Factory block (a glowing blue tesseract) in the world, then right-click it to step into your plot
> - Only one Pocket Factory per player, and only its owner can use it
> - Pick it back up with a Wrench (Sneak + Right-click) to move it somewhere else
> - The Overworld block (a green tesseract) in the centre of your plot takes you back out
> - Your plot starts as a 2×2 chunk room closed by Floor, Wall and Glass Factory blocks that can't be broken or moved
> - The glass roof lets daylight in, so crops grow without any lamp
> - Level I, II and III Upgrades grow your plot to 4×4, 8×8 and 12×12 chunks (use them in order, right-click one of your plot's walls, then confirm in the chat)
> - All four items are crafted in the Mechanical Crafter (Create), with a mid-game recipe
> - Your plot stays loaded while you are inside, or as long as the chunk of your Pocket Factory is loaded in the world (it falls asleep 30 seconds after that chunk unloads)
> - 4 new Ponder scenes explaining all of it (hold W on the Pocket Factory)
> - Connected textures on the Glass Factory (seamless roof) and the Floor Factory (same look as Create's Andesite Casing)
> - Tooltips on the Pocket Factory and the Upgrades

> [!note]- Architectury API 13.0.12
> **Architectury v13.0.12 for 1.21**
> Updated at **2026-11-14 11:29**.
> Click here for changelog

> [!note]- AzureLib 3.2.8
> v3.2.8
>
> **Additions**
>
> - Added the Simple API (`AzSimple`), an optional beginner-friendly way to animate entities, items and block entities with one renderer class and no animator, controller or dispatcher. Model, texture and animation paths are found by name, idle/walk/death and custom `when` states play automatically, and `AzSimple.play`, `loop` and `stop` trigger animations from server or client code. Triggered animations support priorities, interrupt policies and holding the last frame, and extra layers support bone masks, additive blending, weights, fades and conditions.
>   …

> [!note]- Climbable Ropes for Create Aeronautics 2.2.2
> **Fixed**
>
> - Fixed climbers sliding along and flipping over flat or near-flat ropes when the camera turns
> - Fixed climbers continuing to climb down past the lower end of a rope once their feet reach it
> - Fixed the climbing grip not reaching the rope on mid-slope ropes and for scaled players

> [!note]- Collective 8.86 neo
>
> - Improved schematic support for older and newer versions.Entities from schematic files are now placed at their exact saved position, and keep their passengers.
> - Fixed block data not loading correctly from newer WorldEdit .schem files.
> - Fixed the dimension picker in the config screen showing no dimension name.The complete changelog with detailed information about previous versions can be found on my website: >

> [!note]- Corpse x Curios API Compat 4.2.1
>
> - Fixed the item blacklist not working on 1.21.1 and newer
> - Item blacklist now accepts item tags (e.g. #modid:tag)
> - Added blacklisted\_slots config: curio slot types that items are never restored into
> - Added swap\_occupied\_slots config: if the original slot is taken, the restored item goes back in and the current item moves to the inventory (Curse of Binding items are never swapped out)
> - Fixed curios being lost or put in the wrong slot (cosmetic vs normal) when restored alongside slot-adding items
> - Fixed curios that could not be re-equipped keeping leftover slot data
> - Removed debug log spam when checking for cursed items

> [!note]- Create Encased 1.10.1
> CreateEncased 1.10.1:
>
> **Additions**
>
> - Auto Clutch now has a display source to show the current percentage of power it is receiving. It is also compatible with comparators
>
> **Bug Fixes**
>
> - Fix Configurable Gearbox not transforming properly when rotated
> - Removed deploying wooden shaft and cogwheels recipe because there were conflicts with the cogwheel recipes
> - Recaser not working on deployers

> [!note]- Create: Let The Adventure Begin 4.1.1
> Let The Adventure Begin 4.1.1
> Small bug fixes

> [!note]- CreativeCore 2.13.54
>
> - Fixed any player being able to modify configuration of client fields
> - Fixed being able to open block inventories far away
> - Forbid to open guis of items and blocks from client side
> - Added to check if a gui was opened legitimately
> - Small improvement to named type registry

> [!note]- Easy NPC 7.19.0
>
> - Fixed by keeping hidden skin layers of one NPC from hiding them on others of the same type.
> - Fixed custom poses of zombie-like and enderman NPCs being overwritten by their arm animation.
> - Fixed hidden heads of villager and zombie villager NPCs showing again with a profession.
> - Fixed hidden body parts showing again while walking with the "DEFAULT" or "NONE" animation.
> - Fixed zombified piglin NPCs burning in daylight.
> - Fixed the "Lock Body" label running outside the rotation screen.
> - Fixed the projectile "Item ID" field hiding the start of the item ID.
> - Fixed the English name of the orc warrior, which was spelled "Ork Warrior".
> - Fixed the vanilla pose buttons changing their order after each game start.

> [!note]- Easy NPC: Config UI 7.19.0
> Même changelog que Easy NPC.

> [!note]- Easy NPC: Core 7.19.0
> Même changelog que Easy NPC.

> [!note]- Entity Culling 1.12.1
>
> - Add api for other mods to do custom culling without mixins

> [!note]- Just Enough Effect Descriptions (JEED) 2.3.6
>
> - fixed beacom effects being clickable with emi on

> [!note]- Keybind Atlas 3.0.0
> New features:
>
> - **New display of numpad/mouse**: Now, they show on the corner instead of having to switch to another area.
> - **Improved unassigned and filter lists**: Both panels show mods and actions in separate scrolling lists. The filter panel keeps checkboxes for whole mods and individual actions.
> - **Controllable Mod Compat**: Full controllable integration (Playstation and Xbox layouts), including assignment editing and radial menu edit. Controller sets support included. Please report if any bugs show up!
> - **Better Keybind Bundles Compat**: Added a visual radial for editing the bundles, as well as creating new ones.
>
> Bug fixes:
>
> - Fixed some crashes with other mods.
> - Fixed not being able to assign an action to ctrl, shift, alt and other modifiers individually.
>   …

> [!note]- MezzConfig 0.7.1
>
> - Bump version to 0.7.1 - mezz
>   - Resolve API baselines from released artifacts - mezz
>   - Expose stable config serializer value types - mezz
>   - Expose config description localization keys - mezz
>   - Expose immutable sorting snapshots - mezz
>   - Bump version to 0.6.9 - mezz
>   - Dispatch config listeners outside schema locks - mezz
>   - Add Simplified Chinese translation - jim139129
>   - Use AtomicFile for config file operations - mezz
>   - Bump version to 0.6.8 - mezz

> [!note]- Mob Plaques 21.1.2
> **Fixed**
>
> - Fixed extreme lag and client freezes when looking at entities with a position far away
> - Fixed excessive entity lookups and log spam when another mod gives the camera entity an abnormally large bounding box
> - Fixed a crash when another mod renders entities with a camera that is not usable, such as Sable

> [!note]- MobSpawnController 1.4.1
> **中文**
>
> - 修复真菌感染孢子等模组通过感染或进化直接生成的生物读不到属性配置的问题。血量上限、护甲等配置现在会生效。未知来源的受伤生物会保留当前血量，若当前血量超过新上限，则降到新上限。关闭肉囊的全部生成开关可以拦截它的直接生成。
> - 将属性修改与装备和 NBT 方案分开处理。默认方案覆盖已识别来源。要给未知来源的生物套用方案，请在来源白名单中勾选「未知来源」。
> - Gateways to Eternity 的波次生物会应用配置的基础属性，并保留普通和无尽波次的属性倍率。
> - 数值、搜索和装备方案等所有输入框在选中时都会显示闪烁光标。
>
> **English**
>
> - Fixed attribute overrides for mobs spawned directly by infection or evolution in mods such as Fungal Infection: Spore. Configured max health, armor, and other attributes now apply. Injured mobs of unknown origin keep their current health up to the new maximum. Turning off all spawn switches for Mounds blocks their direct spawns.
>   …

> [!note]- Moonlight Lib 3.8.3
>
> - fixed some lifecycle issues, minor leaks on the world screen only

> [!note]- Not Enough Recipe Book 0.6.2
>
> - Backported from 1.21.4 to 1.21.1

> [!note]- Ore Harvester 2.2 neo
>
> - Moved the pickaxe blacklist into the config, with an in-game picker.The old blacklist file is moved over automatically.The complete changelog with detailed information about previous versions can be found on my website: >

> [!note]- Packed Packs 2.4.0
>
> - Added ability to reorder profiles from the profiles sidebar by dragging with the leftmost
>   button.
> - Added descriptions to profiles, which are shown as tooltips on hover or
>   focus.
>   - Can be edited from the edit button on the profiles sidebar
> - Added option to swap actions of the "Show Packs" button with the transfer sprite and quick transfer (double click)
>   shortcut.
>   - When on, the "Show Packs" button will instead transfer all packs within the folder, and the Select/Deselect button
>     will open the folder. Double-clicking will now also open the folder instead of transferring all packs.
>   - Can be toggled on, off, or for unlocked folders only
> - Added option to configure the max width of the Packed Packs screen.
>   …

> [!note]- Particular Reforged 1.6.1
>
> - **Update notice.** The one-time chat message about new effects now only shows in worlds that existed before the update, not in newly created ones.
> - **Config.** New `enabledEffects.updateNotice` option to turn that message off.

> [!note]- Picture Mode 1.1.8
> **Changes**
>
> - Made camera rotation only possibly by right-clicking
>
> **Fixes**
>
> - (26.3) Fixed camera being rotated when trying to pan the camera
> - (26.3) Fixed incompatibilities with NeoForge 26.3.0.1-beta and newer

> [!note]- Punchy! 3.2b
> **Punchy v3.2b**
>
> A hotfix for 3.2a.
>
> **Fixes**
>
> - Your hand no longer flickers, or turns into Minecraft's hand, while you hold foods or blocks that a mod gives a quality or changes the food value of, such as with Kaleidoscope Cookery or Quality Food. The item no longer shakes either.
> - Item physics keep their own settings after you save a pose in the Hand Editor, so a lantern no longer swings wildly once a profile is saved.
> - With Spatial GUI, your hand now moves in the inventory when your main hand is set to Left, too.
> - With Essential, an outfit that covers your arms now shows its sleeves and gloves on Punchy's arms, instead of leaving your hands invisible and your item floating.
>   …

> [!note]- Punchy! Moves 1.0.9
> **Fixes**
>
> - Fixed the custom third-person camera shaking by itself when the crosshair rests on the edge of a nearby block (close-range framing no longer toggles on and off).
> - Fixed punching while holding a bow freezing the legs: walking or sprinting while attacking with a bow (without shooting) made the player stand still and slide. The legs now keep the walk and sprint cycle under the punch.
> - Fixed the Spatial GUI menu being placed upside down when looking up or down with the vanilla third-person camera (F5). Spatial GUI compatibility now only applies when the menu is opened from the Punchy camera; from the vanilla camera, Spatial GUI keeps its own native behavior.
>   …

> [!note]- Punchy! Studio 1.2.0
> **Punchy! Studio 1.2.0**
>
> - **Import from Blockbench.** Drop a `.bbmodel` project or a Bedrock animation or geometry file on the editor, or use File > Import from Blockbench. In third person the clips go in an animation file of your pack, in first person each animation becomes a project, and in the Model workspace a project brings its cubes, images and animations.
> - **Onion skin in both Animation workspaces.** View > Onion Skin or O shows ghosts of the poses around the playhead, blue before it and orange after it, at the keys or every few frames. Edit > Preferences sets how many.
> - **Held items in third person.** The stage holds your real items at the item bones, and in the Game View the item plays the clip's `right_item` and `left_item` keys with Punchy! Moves 1.0.7.
>   …

> [!note]- Reconnectible Chains 2.5.1
> **Changed**
>
> - Improved chain rendering performance (@jitterdev).

> [!note]- ShatterLib | OctoLib 0.6.3.2
>
> - Fixed random config reloading errors

> [!note]- Sophisticated Backpacks 3.26.21.2249
> **Fixes**
>
> - Fixed backpack jukebox playback remaining active after death

> [!note]- Sophisticated Core 1.5.35.2473
> **Features**
>
> - Added shared fluid storage support
>   **Fixes**
> - Fixed controller extraction missing items across chunk-loading boundaries

> [!note]- Unique Dark 2.10
> **New**
>
> - Added a "secret" Dinnerbone villager texture variant
> - Added the purple realms button
>
> **Updated**
>
> - New updated Hopper texture (full version exclusive)
> - Updated the Beacon texture (full version exclusive)
> - Updated the Crafter texture (full version exclusive)
> - Small change to the Exposed Copper Chest texture (full version exclusive)
> - Some color tweaks to the Book and Quill texture
> - New recipe book button
> - Removed the titles from the hopper in a minecart and chests in boats

> [!note]- Villager Names 9.0 neo
> The custom names are now editable in-game.Found in the 'Extra Config Files' tab of the config.The complete changelog with detailed information about previous versions can be found on my website: >

## Configs

Neoforge Version : `21.1.265` => `21.1.266`

- Optimisation des FPS (+20 à 45 FPS en moyenne)

- Removed :
  - [Create: Pocket Factory](https://modrinth.com/mod/create-pocket-factory)

- Added :
  - [Let it Walk!](https://www.curseforge.com/minecraft/mc-mods/let-it-walk)
  - [Create: SchemCore](https://0xystudio.com/)
