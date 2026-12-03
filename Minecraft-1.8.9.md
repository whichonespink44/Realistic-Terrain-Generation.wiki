# RTG for Minecraft 1.8.9

Still enjoy playing Minecraft **1.8.9**? You're in the right place. This page will help you get RTG installed, set up your favourite biome mods, and tweak things to your liking.

RTG gives the Overworld more varied, natural-looking terrain using the biomes you already have. It adds a **Realistic** world type, but no new blocks, items, mobs or biomes. Your Nether and End are left alone too.

Start with **RTG 2.1.0.0**, the latest release for 1.8.9. A new world is strongly recommended when updating to this release. Before updating an existing installation, read [Updating Existing Worlds](#updating-existing-worlds).

## Contents

- [Downloads](#downloads)
- [Requirements](#requirements)
- [Installation](#installation)
- [Biome Support](#biome-support)
- [Configuration](#configuration)
- [Mod Compatibility](#mod-compatibility)
- [Updating Existing Worlds](#updating-existing-worlds)
- [Performance](#performance)
- [Known Issues and Troubleshooting](#known-issues-and-troubleshooting)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Reporting Problems](#reporting-problems)
- [Mod Packs and Licence](#mod-packs-and-licence)
- [Credits and Further Reading](#credits-and-further-reading)

## Downloads

You can download RTG from either of these sites:

- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/realistic-terrain-generation/files/all?page=1&pageSize=20&version=1.8.9)
- [GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation/releases/tag/1.8.9-2.1.0.0)

## Requirements

| Component | Requirement |
|---|---|
| Minecraft | **1.8.9** |
| Mod loader | **[Minecraft Forge 11.15.1.2318](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.8.9.html)**, recommended for Minecraft 1.8.9 |
| RTG | **2.1.0.0** |
| Geographicraft (formerly Climate Control) or BiomeTweaker | Needed for Biomes O' Plenty. Vanilla biomes work without either helper. |
| PinkLib | Not needed for RTG on 1.8.9. |

### When do I need Geographicraft or BiomeTweaker?

You'll need **either Geographicraft OR BiomeTweaker** if you want to use RTG with **Biomes O' Plenty**.

RTG takes care of the terrain. These helpers let Biomes O' Plenty's biomes appear in a Realistic world, and can also help you choose which biomes appear and how they are distributed. Installing Biomes O' Plenty alone is not the complete setup.

Use the Minecraft 1.8.9 files from [Geographicraft](https://www.curseforge.com/minecraft/mc-mods/climate-control-geographicraft) or [BiomeTweaker](https://www.curseforge.com/minecraft/mc-mods/biometweaker), along with any dependencies listed for the particular file you download.

The other supported biome mods do not need either helper just to work with RTG, although they may have their own dependencies.

## Installation

### Singleplayer

1. Install Forge for Minecraft 1.8.9 and launch that instance once.
2. Close Minecraft and place `RTG-1.8.9-2.1.0.0.jar` in the instance's `mods` folder.
3. Install any biome mods and their dependencies, using their 1.8.9 versions.
4. If using Biomes O' Plenty, install and configure Geographicraft or BiomeTweaker as described in [Configuration](#configuration).
5. Launch Minecraft. RTG creates its configuration files on startup.
6. Create a new world and choose **Realistic** as the world type under **More World Options**.
7. Create the world and have a look around.

RTG's world-type reminder can help you catch an accidental Default world. You can turn the reminder off in RTG's configuration if you don't want it.

### Multiplayer Servers (SMP)

1. Install a Forge 1.8.9 server.
2. Put RTG and the server's other required mods in its `mods` folder.
3. Start and stop the server once to generate the configuration files, then configure any biome helper you are using.
4. In `server.properties`, set:

   ```properties
   level-type=RTG
   ```

5. Use a new world folder, then start the server.

Changing `level-type` does not turn an existing world into a freshly generated RTG world. Back up anything you want to keep before changing the server's world setup.

### Do players need RTG installed?

RTG itself can run on the server without players installing it. However, players still need any other mods required by the server, including mods that add blocks or items. A server using modded biome content may therefore require a matching client mod pack even though RTG itself does not.

## Biome Support

RTG supports vanilla Overworld biomes and has built-in support for the following biome mods in **2.1.0.0**.

The versions below are the recommendations from the original 1.8.9 forum instructions. Always download a file made for Minecraft 1.8.9.

| Mod | Recommended version | Notes |
|---|---|---|
| [Biomes O' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty/files/all?page=1&pageSize=20&version=1.8.9) | 3.0.0.1924 or later | Requires Geographicraft or BiomeTweaker to include its biomes in a Realistic world. |
| [AbyssalCraft](https://www.curseforge.com/minecraft/mc-mods/abyssalcraft/files/all?page=1&pageSize=20&version=1.8.9) | 1.9.2 or later | Includes the Darklands biomes and Coralium Infested Swamp. |
| [BuildCraft](https://www.curseforge.com/minecraft/mc-mods/buildcraft/files/all?page=1&pageSize=20&version=1.8.9) | 7.2.3 or later | Desert and Ocean Oil Field biomes. |
| [Flowercraft](https://www.curseforge.com/minecraft/mc-mods/flowercraft/files/all?page=1&pageSize=20&version=1.8.9) | 3.02 or later | Phantasia biome. |
| [Highlands Uncharted Territory](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/2494877-highlands-uncharted-territory-finally-for-1-8-9) | 3.1.0 or later | The 1.8.9 Highlands continuation. |
| [Minestrappolation 4](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/2480301-minestrappolation-4-pipes-and-teleporters) | 4.3.0 or later | Redwood Forest and The Frost biomes. |
| [Thaumcraft 5](https://www.curseforge.com/minecraft/mc-mods/thaumcraft/files/all?page=1&pageSize=20&version=1.8.9) | 5.2.4 or later | Magical Forest, Tainted Land and Eerie biomes. |
| [Afraid of the Dark](https://www.curseforge.com/minecraft/mc-mods/afraid-of-the-dark/files/all?page=1&pageSize=20&version=1.8.9) | 1.1.2 or later | Includes support for its forest biome. |

Biome support means that RTG has terrain and surface handling for those biomes. It does not guarantee that every structure, decoration or other feature from the same mod works in every combination of mods.

### What about unsupported biomes?

RTG can use a fallback biome when it encounters a biome without its own RTG implementation. The `Patch Biome ID` setting controls that fallback and defaults to Plains, biome ID `1`.

This is a fallback, not full support for the other mod. If a biome looks wrong, check whether it is supported before changing terrain settings. RTG may also log warnings about biomes from other dimensions that never appear in the Overworld; those warnings do not necessarily mean your world has a problem.

## Configuration

Close Minecraft or stop the server before editing configuration files. Keep a backup, change a few things at a time, and test in a new world so you can see what the settings actually do.

### RTG configuration files

RTG keeps its configuration in **`config/RTG/`**:

- **`rtg.cfg`** contains the main settings.
- **`biomes/`** contains biome settings, grouped by the mod that supplies them.

The release includes settings for vanilla biomes and the eight supported biome mods. You can inspect the [example configuration files](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/config/RTG).

Use the files generated by your installation as the starting point. Configurations from other Minecraft versions are not interchangeable.

### What can I configure?

The main configuration covers:

- **Terrain and surfaces:** RTG surface generation, bedrock blocks and layers, desert dunes, plateau block patterns, cliff shadow blocks, and snow layers.
- **Rivers and lakes:** river frequency, width and bends; scenic lake frequency, size and shoreline shape; lake biome IDs; surface and underground lakes; and flowing water and lava.
- **Caves and ravines:** whether they generate and how frequently, including RTG's cave and ravine modifications.
- **Decorations:** RTG decorations, boulders, shrubs, trees and lush riverbanks in hot biomes.
- **Trees:** growing RTG trees from saplings, allowing trees on sand, shrubs below the surface, and bark-covered logs.
- **Structures:** villages, ocean monuments, mineshafts, strongholds, scattered features such as temples and huts, and dungeon frequency.
- **Ores and volcanoes:** ore-generation switches, volcano frequency, eruptions and volcano blocks.
- **Troubleshooting:** logging, structure-error handling, the unsupported-biome fallback, and the world-type reminder.

The biome files provide more specific settings for each biome, including surface blocks, cliff blocks and decorations where that biome exposes them. Not every biome has the same options.

### A few settings worth knowing about

| Setting or feature | What to expect |
|---|---|
| RTG surfaces and decorations | Separate switches let you control RTG's surface replacement and decoration passes. Turning these off changes the result substantially. |
| Ravines | Disabled by default in the release's main configuration. Caves have their own settings. |
| Lush riverbanks in hot biomes | Surface changes and decorations have separate switches. Both are enabled by default. |
| RTG trees from saplings | Enabled by default, with a default one-in-two chance for RTG to attempt its tree generation when a sapling grows. The biome, sapling type and available space still matter. |
| Bark-covered logs | Allowed by default. This controls the use of logs with bark on all sides in RTG trees. |
| Ocean monuments | RTG provides monument-generation settings. Keep minimum separation smaller than spacing when changing those values. |
| Unsupported-biome fallback | `Patch Biome ID` defaults to `1`, Plains. Setting it to `-1` disables the patcher. |
| World-type reminder | Enabled by default to help you remember to select Realistic when creating a world. |

### Geographicraft

Geographicraft controls biome placement, climate distribution and related biome-selection settings. RTG supplies the terrain for the biomes it selects.

Install the 1.8.9 version and its listed dependencies, launch once to generate its files, then configure the biome mods you want to include. Keep **Realistic** as the world type.

For downloads and the mod's own instructions, see [Geographicraft](https://www.curseforge.com/minecraft/mc-mods/climate-control-geographicraft).

### BiomeTweaker

RTG includes BiomeTweaker examples for several setups. Use the examples from the **1.8.9 release**, not a newer branch of the repository.

| Setup | Example files |
|---|---|
| RTG with vanilla biomes | [RTG example](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/biometweaker/RTG) |
| Biomes O' Plenty | [Biomes O' Plenty example](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/biometweaker/BiomesOPlenty) |
| AbyssalCraft | [AbyssalCraft example](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/biometweaker/AbyssalCraft) |
| BuildCraft | [BuildCraft example](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/biometweaker/BuildCraft) |
| Thaumcraft | [Thaumcraft example](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/biometweaker/Thaumcraft) |

Each example contains `BiomeTweaker.cfg` and an `RTG.cfg` script. The configuration's `include` list loads that script.

Back up your existing BiomeTweaker files before using an example. If your mod pack already has scripts, merge the relevant changes rather than replacing the whole setup. Check the biome IDs against your installation, especially if you have changed biome IDs or installed several biome mods. If you use mods that add dimensions, check that your script does not include their dimension-only biomes in the Overworld.

These examples are starting points, not a ready-made script for every possible mod pack. There are no separate bundled examples for Highlands Uncharted Territory, Minestrappolation, Flowercraft or Afraid of the Dark in this release.

## Mod Compatibility

RTG works alongside many other mods, but mods that replace Overworld generation or assume a particular world type can need extra attention.

If you are building a mod pack, start with RTG and the required biome setup, then add other world-generation mods in small groups. That makes it much easier to work out which combination caused a problem.

## Updating Existing Worlds

**Back up your world and configuration before updating.** The final release strongly recommends starting a new world and resetting RTG's configuration. Some earlier RTG worlds are incompatible with this release, so do not assume an existing world can be safely updated.

1. Close Minecraft or stop the server.
2. Back up the world, the existing RTG JAR and `config/RTG/`.
3. Replace the old RTG JAR with `RTG-1.8.9-2.1.0.0.jar`. Do not leave both versions in `mods`.
4. Move the old `config/RTG/` folder out of the configuration directory so RTG can generate fresh files.
5. Launch once, then close Minecraft or stop the server before reviewing the new configuration. Re-apply wanted changes carefully rather than copying the old folder straight back.
6. Start a new Realistic world and check your biome and mod setup before committing to it.

Updating does not regenerate chunks you have already explored. Changes to terrain generation, biome selection or configuration can create visible chunk borders between old and newly generated chunks.

Changing a Default or Biomes O' Plenty world to RTG is not a substitute for creating a new Realistic world. Test any experiments on a copy.

## Performance

Generating new terrain can be more demanding than exploring chunks that already exist. If you see pauses while travelling, first check whether they happen mainly while new chunks are being generated.

- Try a lower render distance while exploring.
- Test a new world with a smaller mod list to separate RTG generation from another mod's decorations or structures.
- Avoid changing several generation settings at once while diagnosing a problem.
- Keep backups before trying a chunk pregenerator or other world-management tool.

## Known Issues and Troubleshooting

### The world looks like normal Minecraft

Check that you selected **Realistic** when creating the world. On a server, check `level-type=RTG` and that you are using a new world folder. Installing RTG does not automatically convert an existing world.

### Biomes O' Plenty biomes are missing

Check that Geographicraft or BiomeTweaker is installed and configured to include them. Keep the world type set to **Realistic**, and check the biome IDs in any scripts you use.

### RTG warns that a biome is unsupported

First check whether the biome is one that can actually appear in your Overworld. The warning can also include biomes belonging to other dimensions. For an unsupported Overworld biome, check your biome-selection configuration and RTG's fallback setting.

### Changing a setting did not change the terrain

Existing chunks keep their terrain. Test in a new world or newly generated chunks, and restart after editing configuration files. Make sure you edited the files for the correct instance or server.

### A structure is missing or generation crashes

Keep the full log and crash report, along with the seed, coordinates and mod versions. Test with a smaller mod list if possible. RTG includes structure-error handling, but that does not make every other mod's structures compatible.

Do not turn on the setting that deliberately crashes on structure exceptions just to fix a missing structure. It is a debugging option.

## Frequently Asked Questions

### Does RTG add new biomes, blocks or mobs?

No. It changes terrain generation using vanilla biomes and supported modded biomes. Any extra blocks, items or mobs come from the other mods you install.

### Does it change the Nether or End?

No. RTG's Realistic world type is for the Overworld.

### Can I use it without biome mods?

Yes. RTG supports vanilla Overworld biomes, and you do not need Geographicraft or BiomeTweaker for a vanilla-biome setup.

### Can I use a seed from a normal Minecraft world?

Yes, but do not expect the same landscape. The seed is used by a different terrain generator, and biome mods or biome-selection helpers can change the result too.

### Can I grow RTG trees from saplings?

Yes, in an RTG world, when the feature is enabled. RTG checks for a suitable tree for the biome and sapling type, and there must be enough space. The default chance is one in two for an RTG attempt, so not every sapling growth produces an RTG tree.

### What about villages, temples and ocean monuments?

RTG includes generation and configuration for these structures. Their placement depends on the terrain, biomes and settings. Other mods' structures may have their own requirements or world-type restrictions.

### Do players need RTG on a server?

Not for RTG itself. They may still need the server's other mods. See [Do players need RTG installed?](#do-players-need-rtg-installed).

### Can I use configuration files or Workbench from modern RTG?

No. This version has its own configuration format and generation code. Use the 1.8.9 files and instructions on this page.

### Is this version still being developed?

Development for Minecraft 1.8.9 has ended, but you're still welcome to ask for help on [GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues) or [Discord](https://discord.gg/rVAhxRxtB2).

## Reporting Problems

If you need help, use [GitHub Issues](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues) or join the [Discord](https://discord.gg/rVAhxRxtB2).

Please make it clear that you are using **Minecraft 1.8.9 and RTG 2.1.0.0**. Include as much of the following as you can:

- Your Forge version and the versions of relevant mods.
- Whether you are playing singleplayer or on a server.
- The world seed, coordinates and biome where the problem occurs.
- What you expected to happen and what happened instead.
- Steps to reproduce it, ideally in a new world.
- Any RTG, Geographicraft or BiomeTweaker configuration changes.
- The full crash report and relevant log, if there is one.
- Whether it also happens with a smaller mod list.

Check existing issues first in case someone has already found an answer. For a problem involving another mod, include that mod's version rather than just saying you are using the latest one.

## Mod Packs and Licence

You're welcome to include RTG in your mod pack. Please link to [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation) so players can find installation help and information about the mod.

RTG is licensed under the **GNU General Public License v3.0**. See the [licence](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/1.8.9-2.1.0.0/LICENSE.txt) for the terms that apply when distributing or modifying it.

## Credits and Further Reading

This version of RTG was developed by Team RTG and its [contributors](https://github.com/whichonespink44/Realistic-Terrain-Generation/graphs/contributors?all=1).

- [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation)
- [RTG 2.1.0.0 release notes](https://github.com/whichonespink44/Realistic-Terrain-Generation/releases/tag/1.8.9-2.1.0.0)
- [Source code for this release](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0)
- [Example RTG configuration](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/config/RTG)
- [Example BiomeTweaker configurations](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.8.9-2.1.0.0/etc/biometweaker)
- [Discord](https://discord.gg/rVAhxRxtB2)
