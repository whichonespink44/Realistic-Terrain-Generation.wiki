# RTG for Minecraft 1.12.2

Still enjoy playing Minecraft **1.12.2**? You're in the right place. This page will help you get RTG installed, set up your favourite biome mods, and tweak things to your liking.

RTG gives the Overworld more varied, natural-looking terrain using the biomes you already have. It adds an **RTG - Realistic** world type, but no new blocks, items, mobs or biomes. Your normal Nether and End generation are left alone too.

This page covers **RTG 6.1.0.0-snapshot.1**, the latest published official RTG build for 1.12.2. It is a **testing snapshot**, not a finished stable release. Use a new world and fresh RTG configuration. Before changing an existing installation, read [Updating Existing Worlds](#updating-existing-worlds).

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

- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/realistic-terrain-generation/files/all?page=1&pageSize=20&version=1.12.2)
- [GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation/releases/tag/1.12.2-6.1.0.0-snapshot.1)

Choose **6.1.0.0-snapshot.1** for Minecraft **1.12.2**. These instructions cover the original RTG release, rather than a fork or a build compiled from later source changes.

For an alternative continuation of RTG for Minecraft 1.12.2, see [RTG Plus](https://www.curseforge.com/minecraft/mc-mods/realistic-terrain-generation-plus). It is a separate project, so follow its own installation and compatibility instructions.

## Requirements

| Component | Requirement |
|---|---|
| Minecraft | **1.12.2** |
| Mod loader | **[Minecraft Forge 14.23.5.2859](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.12.2.html)**, the recommended Forge build for 1.12.2 |
| RTG | **6.1.0.0-snapshot.1** |
| Geographicraft or BiomeTweaker | Needed to include Biomes O' Plenty biomes in this RTG setup. Vanilla biomes work without either helper. |
| PinkLib | Not needed for RTG on 1.12.2. |

### When do I need Geographicraft or BiomeTweaker?

Use **either Geographicraft OR BiomeTweaker** if you want Biomes O' Plenty biomes in an RTG world. RTG supplies their terrain; the helper handles including them in biome generation. Keep **RTG - Realistic** as the world type.

Use the Minecraft 1.12.2 files from [Geographicraft](https://www.curseforge.com/minecraft/mc-mods/climate-control-geographicraft) or [BiomeTweaker](https://www.curseforge.com/minecraft/mc-mods/biometweaker), along with the dependencies listed for the file you download.

Biome support and biome selection are different things. Other mods may add their biomes to ordinary Overworld generation themselves, while some need configuration. Test that the biomes you want actually appear in your chosen setup.

## Installation

### Singleplayer

1. Install Forge for Minecraft 1.12.2 and launch that instance once.
2. Close Minecraft and put `RTG-1.12.2-6.1.0.0-snapshot.1.jar` in its `mods` folder.
3. If the instance has configuration from another RTG build, back it up and move its `config/RTG/` folder aside.
4. Install any biome mods and their dependencies, using their 1.12.2 versions. Configure Geographicraft or BiomeTweaker if your setup needs it.
5. Launch Minecraft and create a **new world**.
6. Open **More World Options** and select **RTG - Realistic** as the world type.
7. If wanted, click **Customize** to change the world-generation settings. Click **Done** when finished, then create the world.
8. Check the terrain and biome mix before spending time building in the world.

RTG selects its world type automatically by default, but it is still worth checking before creating the world. You can change that behaviour with `rtgWorldTypeByDefault` in RTG's configuration.

### Multiplayer Servers (SMP)

1. Set up a Forge 1.12.2 server and install RTG and the server's other required mods.
2. Back up and move aside any RTG configuration left by another RTG build.
3. Start and stop the server to generate fresh configuration, then configure your biome mods and helper.
4. In `server.properties`, set:

   ```properties
   level-type=RTG
   ```

5. Choose a new world folder before starting the server for testing.

For custom generation settings, use the singleplayer **Customize** screen to choose the settings and click **Copy Settings to Clipboard**. Paste the resulting JSON on the `generator-settings=` line in `server.properties` before generating the new server world. The copy button becomes available after you change a setting from its default.

Changing `level-type` or `generator-settings` does not convert an existing world. Keep the server stopped while editing these files.

### Do players need RTG installed?

RTG itself can run on the server without players installing it. Players still need any other mods required by the server, including mods that add blocks or items. A modded-biome server may therefore need matching client mods even though RTG itself does not.

## Biome Support

The snapshot includes support for vanilla Overworld biomes and biomes from these **29 mods**. Use Minecraft **1.12.2** versions and install each mod's own dependencies.

| Mod | Version guidance | Notes |
|---|---|---|
| [AbyssalCraft](https://www.curseforge.com/minecraft/mc-mods/abyssalcraft/files/all?page=1&pageSize=20&version=1.12.2) | 1.9.4.3 or later | Use the 1.12.2 release. |
| [Auxiliary Biomes](https://www.curseforge.com/minecraft/mc-mods/auxiliary-biomes) | Latest stable for 1.12.2 | |
| [Better Agriculture](https://www.curseforge.com/minecraft/mc-mods/better-agriculture/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Biomes O' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty/files/all?page=1&pageSize=20&version=1.12.2) | 7.0.1.2399 or later | Configure Geographicraft or BiomeTweaker. |
| [Biomes You Go](https://www.curseforge.com/minecraft/mc-mods/oh-the-biomes-youll-go/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | Use the original 1.12.2 mod. |
| [Bionisation](https://www.curseforge.com/minecraft/mc-mods/bionisation-3/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [BuildCraft](https://www.curseforge.com/minecraft/mc-mods/buildcraft/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | Biome integration is detected through BuildCraft Energy. |
| [Candy Mod](https://www.curseforge.com/minecraft/mc-mods/candy-world/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Defiled Lands](https://www.curseforge.com/minecraft/mc-mods/defiled-lands/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Douglas Forest](https://www.curseforge.com/minecraft/mc-mods/douglas-forest/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Environs++](https://www.curseforge.com/minecraft/mc-mods/environs/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| Explorercraft | Latest stable for 1.12.2 | |
| [Floricraft](https://www.curseforge.com/minecraft/mc-mods/floricraft) | Latest stable for 1.12.2 | |
| Fyrecraft | Latest stable for 1.12.2 | |
| [Gravity Falls](https://www.curseforge.com/minecraft/mc-mods/gravityfalls-mod/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Mist Biomes](https://www.curseforge.com/minecraft/mc-mods/mist-biomes/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Odioita Mod](https://www.curseforge.com/minecraft/mc-mods/odioita-mod/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Plants](https://www.curseforge.com/minecraft/mc-mods/plants/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Project: Vibrant Journeys](https://www.curseforge.com/minecraft/mc-mods/project-vibrant-journeys/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| Real World | Latest stable for 1.12.2 | |
| [Redwoods](https://www.curseforge.com/minecraft/mc-mods/redwoods/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Rockhounding: Surface](https://www.curseforge.com/minecraft/mc-mods/rockhounding-mod-surface) | Latest stable for 1.12.2 | |
| [Spooky Biomes](https://www.curseforge.com/minecraft/mc-mods/mysterious-lands/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [SugiForest](https://www.curseforge.com/minecraft/mc-mods/sugiforest) | Latest stable for 1.12.2 | |
| Terscraft | Latest stable for 1.12.2 | |
| [Thaumcraft](https://www.curseforge.com/minecraft/mc-mods/thaumcraft/files/all?page=1&pageSize=20&version=1.12.2) | Latest available for 1.12.2 | Use Thaumcraft 6. |
| [Traverse](https://www.curseforge.com/minecraft/mc-mods/traverse-reforged/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Vampirism](https://www.curseforge.com/minecraft/mc-mods/vampirism-become-a-vampire/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |
| [Zoesteria](https://www.curseforge.com/minecraft/mc-mods/zoesteria/files/all?page=1&pageSize=20&version=1.12.2) | Latest stable for 1.12.2 | |

Support applies to the biomes implemented by RTG, not necessarily every biome or feature in every release of another mod. Test your mod combination in a new world.

### What about unsupported biomes?

RTG uses a fallback when it encounters a biome without an RTG implementation. The `patchBiome` setting defaults to `minecraft:plains` and uses a biome registry name, such as `modid:biome_name`.

This is a fallback, not full support for the other mod. If you choose a missing biome or one without RTG support, RTG falls back to Plains and logs the problem.

## Configuration

This version has three places to configure RTG:

| Where | What it controls |
|---|---|
| **Customize** when creating an RTG world | World-generation settings, such as rivers, caves, structures and ores. |
| **`config/RTG/rtg.cfg`** | Shared settings such as tree behaviour, surface blending, the fallback biome and client options. |
| **`config/RTG/biomes/`** | Settings for individual supported biomes, grouped into mod folders. |

Close Minecraft or stop the server before editing configuration files by hand. Keep backups, change a few settings at a time, and test in a new world.

### World-generation settings

Choose **RTG - Realistic**, then click **Customize** before creating your world. The screen groups settings into four pages:

- **Terrain and surfaces:** sea level, boulders, sand dunes, snow layers, bedrock, caves and ravines.
- **Rivers and lakes:** river size, frequency and bending; scenic lake size, frequency and shoreline bending; water and lava lakes; and water and lava spouts.
- **Structures:** villages, mineshafts, dungeons, temples, ocean monuments, woodland mansions and strongholds.
- **Ores:** deposit size, count and height settings for the listed ores and underground materials.

Click **Done** to keep your choices for the new world. These settings belong to the world, rather than being a replacement for the shared `rtg.cfg` file. For servers, see [Multiplayer Servers (SMP)](#multiplayer-servers-smp).

### RTG configuration files

RTG creates **`config/RTG/rtg.cfg`** for its shared settings. These include:

- Automatically selecting the RTG world type.
- The world-type information screen.
- The unsupported-biome fallback.
- Lush riverbanks in hot biomes, surface blending and cliff-shadow blocks.
- RTG trees from saplings and their chance of growing.
- RTG tree density, trees on sand, shrub trunks and bark-covered logs.
- Debug logging and additional biome information.

Biome files live in **`config/RTG/biomes/`**, with a folder for each relevant mod. Vanilla biomes use the `vanilla` folder. File names follow biome registry names, so Plains uses `vanilla/plains.cfg` and Forest Hills uses `vanilla/forest_hills.cfg`.

Depending on the biome, settings include surface materials, cliffs, rivers, scenic lakes, beaches, village permissions, tree density, surface blending, fallen logs and other decorations. Not every biome has every optional setting.

Use the files generated by this snapshot as your starting point. Do not copy configuration from another Minecraft version.

### A few settings worth knowing about

| Setting or feature | What to expect |
|---|---|
| Caves and ravines | Both are enabled by default in the world-generation settings. |
| Fallback biome | `patchBiome` uses a registry name and defaults to `minecraft:plains`. |
| RTG trees from saplings | Enabled by default, with a one-in-two chance of an RTG attempt. Sapling type, biome and available space still matter. |
| RTG tree density | `treeDensityMultiplier` defaults to `1.0`. Individual biomes can override it. It does not control every tree added by another mod. |
| Surface blending | Shared and per-biome settings control how neighbouring surfaces blend. |
| Structure spacing | Keep monument and mansion separation smaller than their spacing when changing those settings. |
| Debug logging | Leave it off for normal play. Enable it only when investigating a specific problem. |

### Geographicraft

Geographicraft controls biome placement and distribution. Install its 1.12.2 release and dependencies, launch once to generate configuration, then enable and configure the biome mods you want to use. Keep **RTG - Realistic** as the world type.

For downloads and the mod's own instructions, see [Geographicraft](https://www.curseforge.com/minecraft/mc-mods/climate-control-geographicraft).

### BiomeTweaker

For downloads and instructions, see [BiomeTweaker](https://www.curseforge.com/minecraft/mc-mods/biometweaker). Use its Minecraft 1.12.2 release and follow the instructions for that version when configuring biome selection.

Back up your BiomeTweaker configuration before making changes. If you already have scripts, merge the relevant changes rather than replacing the whole setup. Use biome registry names such as `minecraft:plains`; do not copy numeric-ID scripts from the older RTG guides.

## Mod Compatibility

RTG can run alongside other mods, but world generators, biome-selection tools and mods that place large structures can affect the result. Start with a small setup and add world-generation mods in groups so you can identify problems.

Do not expect two different Overworld terrain generators to control the same world. Biome support also does not guarantee every structure, decoration or feature from that mod works with RTG.

### Other dimensions

The normal setup uses RTG for the Overworld. RTG does not add its own dimensions or replace the normal Nether and End generators.

## Updating Existing Worlds

**Start a new world for this snapshot.** The release explicitly warns that worlds from other RTG builds, including previous betas, are incompatible. It also gives no guarantee that worlds made with this snapshot will work with a later RTG build.

1. Close Minecraft or stop the server.
2. Back up your worlds, RTG JAR and `config/RTG/` folder.
3. Replace the RTG JAR with `RTG-1.12.2-6.1.0.0-snapshot.1.jar`. Do not leave multiple RTG JARs installed.
4. Move the old `config/RTG/` folder aside so the snapshot generates fresh files.
5. Review the new files and re-apply wanted changes individually, where the settings still exist.
6. Create a new RTG world and test your settings and mods before committing time to it.

Changing configuration does not regenerate explored chunks. Later changes to the setup can leave visible chunk borders between old and new terrain. Do not use a change to `level-type` as a way to convert a Default or Biomes O' Plenty world into an RTG world.

## Performance

Generating new terrain can be more demanding than travelling through chunks that already exist.

- Try a lower render distance while exploring.
- Test with fewer world-generation and decoration mods to narrow down pauses or crashes.
- Keep RTG debug logging disabled during normal play.
- Change one group of generation settings at a time and compare new test worlds.
- Back up worlds before trying a pregenerator or another world-management tool.

## Known Issues and Troubleshooting

### The world looks like normal Minecraft

Check that you selected **RTG - Realistic** and created a new world. On a server, check `level-type=RTG` and the world folder being loaded. Installing RTG does not regenerate an old world.

### Biomes O' Plenty biomes are missing

Check that your biome helper is installed and configured to include them, and that you kept the **RTG - Realistic** world type. Check script registry names against the installed BOP release.

### RTG warns that a biome is unsupported

Check whether that biome can actually appear in the Overworld. RTG filters out some known dimension-only biomes, but a warning about another dimension's biome does not by itself prove that your Overworld is broken.

For an unsupported Overworld biome, check your biome-selection setup and the `patchBiome` setting. Do not follow old instructions that use a numeric Patch Biome ID.

### A configuration setting is missing or does nothing

Check that you are editing a file generated by this snapshot. World-generation options belong in the **Customize** screen or server generator settings, while shared and biome options have their own configuration files.

Old example files and older-version instructions may contain settings this snapshot no longer uses. Restart after editing files and test newly generated terrain.

### A biome configuration file is missing

RTG generates configuration for the supported biomes it initialises. Check that the mod is installed, that the biome is registered, and that this snapshot supports it. Look under the appropriate mod folder inside `config/RTG/biomes/`.

### A mod combination crashes or generates strange terrain

Keep the full crash report and log. Record the seed, coordinates, versions and generator settings. Test a new world with a smaller mod list to narrow down the cause before changing several configuration options.

## Frequently Asked Questions

### Does RTG add biomes, blocks, items or mobs?

No. It generates terrain for existing Overworld biomes. Other installed mods may add their own content.

### Can I use it without biome mods?

Yes. Vanilla Overworld biomes are supported without Geographicraft or BiomeTweaker.

### How do I stop a biome from generating?

Use the biome mod's own settings, or a biome-selection helper such as Geographicraft or BiomeTweaker. Changing RTG's surface or decoration settings does not remove a biome from the world.

### Can I use a seed from a normal Minecraft world?

Yes, but expect different terrain. Your biome mods, selection settings and RTG generation settings also affect the result.

### Can I grow RTG trees from saplings?

Yes, when enabled in an RTG world. A suitable tree must exist for the biome and sapling, and it needs enough space. The default one-in-two chance is a chance to attempt RTG generation, not a guarantee that the tree can grow.

### What about villages and woodland mansions?

RTG includes structure-generation settings, including villages and woodland mansions. Their placement still depends on the world and configuration, and other mods' structures may behave differently.

### Do players need RTG on a server?

Not for RTG itself. They may still need the server's other mods. See [Do players need RTG installed?](#do-players-need-rtg-installed).

### Can I use modern RTG configuration or Workbench?

No. This snapshot has its own configuration and world-customisation screen. It does not use PinkLib or the modern Workbench.

### Is this version still being developed?

Development of this official snapshot has ended. You're welcome to ask for help on [GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues) or [Discord](https://discord.gg/rVAhxRxtB2), but there is no promised final 6.1.0.0 release.

## Reporting Problems

If you need help, use [GitHub Issues](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues) or join the [Discord](https://discord.gg/rVAhxRxtB2).

Please make it clear that you are using **Minecraft 1.12.2 and RTG 6.1.0.0-snapshot.1**. Include:

- Forge and relevant mod versions.
- Whether you are playing singleplayer or on a server.
- The seed, coordinates and biome where the problem occurs.
- What you expected and what happened instead.
- Steps to reproduce the problem, ideally in a new world.
- Your world-generation settings and relevant configuration or biome scripts.
- The full crash report and relevant log, with private information removed.
- Whether it happens with a smaller mod list.

Check existing issues first. If you are using a fork, say which one and report problems through that project's support channels.

## Mod Packs and Licence

You're welcome to include RTG in your mod pack. Please link to [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation) so players can find installation help and information about the mod. Make the snapshot status and new-world requirement clear to your players.

RTG is licensed under the **GNU General Public License v3.0**. See the [licence](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/1.12.2-6.1.0.0-snapshot.1/LICENSE.txt) for the terms that apply when distributing or modifying it.

## Credits and Further Reading

This version of RTG was developed by Team RTG and its [contributors](https://github.com/whichonespink44/Realistic-Terrain-Generation/graphs/contributors?all=1).

- [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation)
- [RTG 6.1.0.0-snapshot.1 release notes](https://github.com/whichonespink44/Realistic-Terrain-Generation/releases/tag/1.12.2-6.1.0.0-snapshot.1)
- [Source code for this release](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.12.2-6.1.0.0-snapshot.1)
- [Discord](https://discord.gg/rVAhxRxtB2)
