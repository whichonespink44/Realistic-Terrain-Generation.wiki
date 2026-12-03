# RTG for Minecraft 1.7.10

Still enjoy playing Minecraft **1.7.10**? You're in the right place. This page will help you get RTG installed, set up your favourite biome mods, and tweak things to your liking.

RTG gives the Overworld more varied, natural-looking terrain using the biomes you already have. It adds a **Realistic** world type, but no new blocks, items, mobs or biomes. Your Nether and End are left alone too.

Start with **RTG 1.1.1.7**, the latest release for 1.7.10. If you're updating an existing world, have a look at [Updating Existing Worlds](#updating-existing-worlds) before you jump in.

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

You can download RTG from any of these sites:

- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/realistic-terrain-generation/files/all?page=1&pageSize=20&version=1.7.10)
- [GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation/releases/tag/1.7.10-1.1.1.7)

## Requirements

| Component                                                                                                                           | Requirement                                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Minecraft                                                                                                                           | **1.7.10**                                                                                                                                     |
| Mod loader                                                                                                                          | **[Minecraft Forge 10.13.4.1614 or later](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.7.10.html)**, for Minecraft 1.7.10 |
| RTG                                                                                                                                 | RTG-1.7.10-1.1.1.7                                                                                                                             |
| Climate Control or BiomeTweaker                                                                                                     | Needed for some biome mods; see below. You can use RTG with vanilla biomes without either of these.                                            |
| [FastCraft](https://www.curseforge.com/minecraft/mc-mods/fastcraft/files/all?page=1&pageSize=20&version=1.7.10&showAlphaFiles=hide) | Recommended for better performance, but not required.                                                                                          |
| PinkLib                                                                                                                             | Not needed for RTG on 1.7.10.                                                                                                                  |

### When do I need Climate Control or BiomeTweaker?

You'll need **either Climate Control OR BiomeTweaker** if you want to use RTG with:

- **Biomes O' Plenty**
- **Highlands**
- **Alternate Terrain Generation (ATG)**

You can also use them to choose which biomes appear, how common they are and how big they are. RTG takes care of the terrain; these mods help decide which biomes go where.

The other supported biome mods don't need Climate Control or BiomeTweaker just to work with RTG, although they may have their own dependencies.

Use the Minecraft 1.7.10 files from the [Climate Control / Geographicraft project](https://www.curseforge.com/minecraft/mc-mods/climate-control-geographicraft) or [BiomeTweaker project](https://www.curseforge.com/minecraft/mc-mods/biometweaker). You only need one of them for this setup.

## Installation

### Singleplayer

1. Install Forge for Minecraft 1.7.10 and launch that instance once.
2. Close Minecraft and place `RTG-1.7.10-1.1.1.7.jar` in that instance's `mods` folder.
3. Install any biome mods and their dependencies, using their 1.7.10 versions.
4. If using Biomes O' Plenty, Highlands or ATG, install and configure Climate Control or BiomeTweaker as described above.
5. Launch Minecraft. RTG creates its configuration files on startup.
6. Create a **new world**, open **More World Options**, and choose **Realistic** under **World Type**.
7. Create the world and check that the expected terrain and mod biomes generate.

Select **Realistic**, rather than a biome mod's separate world type, when following this RTG setup.

### Multiplayer Servers (SMP)

1. Set up a Forge 1.7.10 server and install RTG and the required supporting mods in its `mods` folder.
2. Run the server once to generate configuration, then stop it before editing files.
3. Configure the biome-selection tool if your mod combination needs one.
4. In `server.properties`, set:

   ```properties
   level-type=RTG
   ```

5. Use a new world directory, or a separate test server, and start the server.

Changing `level-type` won't turn an existing world into an RTG world. Start fresh for testing, and back up any worlds you want to keep before changing their setup.

### Do Players Need RTG Installed?

If you're joining a server, you don't need RTG installed on your own computer. You can even join with a vanilla client if all the server's mods allow it.

Other mods may still need to be installed on both sides, though. For example, a biome mod that adds its own blocks may need to be in everyone's `mods` folder. For singleplayer, install RTG as normal.

## Biome Support

RTG **1.1.1.7** supports vanilla Overworld biomes and biomes from the 23 mods below. Make sure you download the **1.7.10 version** of each mod, even if there's a newer release for another Minecraft version.

| Biome mod | Version | Notes |
| --- | --- | --- |
| [Biomes O' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty/files/all?page=1&pageSize=20&version=1.7.10) | 2.1.0.1387+ | Requires Climate Control or BiomeTweaker. |
| [ExtraBiomesXL](https://www.curseforge.com/minecraft/mc-mods/extrabiomesxl/files/all?page=1&pageSize=20&version=1.7.10) | 3.16.2+ |  |
| [Enhanced Biomes](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/1294692-enhanced-biomes-2-5-nearly-100-new-biomes-20-10-14) | 2.5+ | Use the 1.7.10 release. |
| [Highlands](https://www.curseforge.com/minecraft/mc-mods/highlands/files/all?page=1&pageSize=20&version=1.7.10) | 2.2.3+ | Requires Climate Control or BiomeTweaker. |
| [Thaumcraft](https://www.curseforge.com/minecraft/mc-mods/thaumcraft/files/all?page=1&pageSize=20&version=1.7.10) | 4.2.3.4+ | Use Thaumcraft 4 for Minecraft 1.7.10. |
| [BuildCraft](https://www.curseforge.com/minecraft/mc-mods/buildcraft/files/all?page=1&pageSize=20&version=1.7.10) | 7.1.7+ |  |
| [Ars Magica 2](https://www.curseforge.com/minecraft/mc-mods/ars-magica-2/files/all?page=1&pageSize=20&version=1.7.10) | 1.4.0.008+ |  |
| [Alternate Terrain Generation (ATG)](https://www.curseforge.com/minecraft/mc-mods/alternate-terrain-generation/files/all?page=1&pageSize=20&version=1.7.10) | 0.11.0+ | Requires Climate Control or BiomeTweaker. |
| [ChromatiCraft](https://www.curseforge.com/minecraft/mc-mods/chromaticraft/files/all?page=1&pageSize=20&version=1.7.10) | V9b+ | Includes Ender Forest, Luminous Cliffs and Rainbow Forest. |
| [AbyssalCraft](https://www.curseforge.com/minecraft/mc-mods/abyssalcraft/files/all?page=1&pageSize=20&version=1.7.10) | 1.9.1.2+ |  |
| [GrowthCraft](https://www.curseforge.com/minecraft/mc-mods/growthcraft-community-edition/files/all?page=1&pageSize=20&version=1.7.10) | 2.5.0+ | Version requirement applies to GrowthCraft Bamboo. |
| [Ridiculous World](https://www.curseforge.com/minecraft/mc-mods/ridiculous-world/files/all?page=1&pageSize=20&version=1.7.10) | 0.1+ |  |
| [Vampirism](https://www.curseforge.com/minecraft/mc-mods/vampirism-become-a-vampire/files/all?page=1&pageSize=20&version=1.7.10) | 0.7.8.5+ |  |
| LotsOMobs | 3.2.0+ |  |
| TofuCraft | 2.1.6+ | Use `2.1.6-MC1.7.10`.  |
| [Forgotten Nature](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/1286390-forgotten-nature-1-7-19-a-natural-addition-to-mc) | 1.6.11+ |  |
| [The Ice Cream Mod](https://www.curseforge.com/minecraft/mc-mods/the-ice-cream-mod/files/all?page=1&pageSize=20&version=1.7.10) | 1.5.0+ |  |
| [Industrial Technologies & More](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/2381040-discontinued-industrial-technologies-and-more-mod) | Snapshot 16w19a+ | Downloads withdrawn by the author. Link goes to the project announcement. |
| [Flowercraft](https://www.curseforge.com/minecraft/mc-mods/flowercraft/files/all?page=1&pageSize=20&version=1.7.10) | **1.9+** |  |
| [Hot Water Mod](https://www.curseforge.com/minecraft/mc-mods/hot-water-mod/files/all?page=1&pageSize=20&version=1.7.10) | Latest stable for 1.7.10 |  |
| In the Darkness | Latest stable for 1.7.10 |  |
| [Eccentric Biomes](https://www.curseforge.com/minecraft/mc-mods/eccentric-biomes/files/all?page=1&pageSize=20&version=1.7.10) | Latest stable for 1.7.10 |  |
| [SugiForest](https://www.curseforge.com/minecraft/mc-mods/sugiforest/files/all?page=1&pageSize=20&version=1.7.10) | Latest stable for 1.7.10 |  |

Most mod names link to their CurseForge files, filtered to Minecraft 1.7.10. Other links go to the original forum thread. Mods without a verified download or project page are left unlinked.

Use the 1.7.10 versions of these mods. RTG supports specific biomes from each mod; this doesn't mean every biome from every mod release will work.

## Configuration

### RTG Configuration Files

RTG creates a `config/RTG/` directory in the Minecraft instance or server:

```text
config/
  RTG/
    rtg.cfg
    biomes/
      vanilla.cfg
      biomesoplenty.cfg
      ...
```

- **`rtg.cfg`** contains general generation and behaviour settings.
- **`biomes/*.cfg`** contains settings grouped by vanilla or supported mod biomes.

Close the game or stop the server before editing configuration, keep a copy of your previous settings, and test generation changes in a new world. Existing chunks do not automatically regenerate to match new settings.

Want to see what the files look like? Here are the examples for RTG 1.1.1.7:

- [Main RTG configuration](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/1.7.10-1.1.1.7/etc/config/RTG/rtg.cfg)
- [Biome configuration directory](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/config/RTG/biomes)
- [Vanilla biome configuration](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/1.7.10-1.1.1.7/etc/config/RTG/biomes/vanilla.cfg)

Each setting has a short comment explaining what it does. Start with the files your installed version creates, since settings can change between releases. The JSON/JSON5 files used by modern RTG won't work here.

### What Can Be Configured?

There's quite a bit you can tweak, including:

- Bedrock blocks and flat bedrock layers.
- RTG biome surfaces and decorations, and the fallback patch biome.
- Cobblestone boulders and Underground Biomes Constructs integration.
- Cave density/frequency, ravines and dungeons.
- Flowing water/lava, surface lakes and underground lakes.
- Dunes, plateaus, rivers, scenic lakes, snow and volcanoes.
- Mineshafts, strongholds, scattered features and villages.
- Ore generation, trees and sapling behaviour.
- Terrain shadowing, GUI notices and debugging.

If you want to change which biomes appear or how often they appear, use Climate Control, BiomeTweaker or the biome mod's own settings.

### Climate Control

After you've launched Minecraft with Climate Control installed, look for:

- `config/climatecontrol.cfg`
- `config/ClimateControl/`, containing additional configuration, including supported biome-mod settings.

Climate Control's defaults are a good place to start. If you're new to tweaking biome generation, it's usually the easier option of the two. Have a look through its settings and change only what you need for your pack; the available options depend on your Climate Control version.

### BiomeTweaker

After launching with BiomeTweaker installed, you'll find a `config/BiomeTweaker/` folder containing:

- `BiomeTweaker.cfg`: the main configuration.
- `ExampleTweaks.cfg`: an example script.
- `output/`: generated information about registered biomes.

If you've used MineTweaker or ModTweaker, BiomeTweaker should feel fairly familiar. To help you get started, there are example setups below. Each pairs **`BiomeTweaker.cfg`** with **`RTG.cfg`**, and the main configuration loads `RTG.cfg` through its `include` list.

1. Back up any existing BiomeTweaker configuration.
2. Choose the example matching your mod setup.
3. Save both files into `config/BiomeTweaker/`. Download the file contents, not a GitHub HTML page.
4. Compare the script's numeric biome IDs with the IDs registered by your pack.
5. Merge with existing tweaks where necessary, then test a new world.

| Example setup | Files |
| --- | --- |
| Vanilla-only RTG | [RTG folder](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/biometweaker/RTG) |
| Biomes O' Plenty | [BiomesOPlenty folder](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/biometweaker/BiomesOPlenty) |
| Highlands | [Highlands folder](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/biometweaker/Highlands) |
| ATG | [ATG folder](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/biometweaker/ATG) |
| Other supplied combinations | [All example folders](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/biometweaker) |

Additional folders cover AbyssalCraft, Ars Magica 2, BuildCraft, ChromatiCraft, ExtraBiomesXL, Enhanced Biomes, Forgotten Nature, GrowthCraft, LotsOMobs, Ridiculous World, Thaumcraft, TofuCraft and Vampirism.

These examples should get you started, but if you're using several biome mods together, you'll need to combine the tweaks for your setup. Check the numeric biome IDs carefully: if your pack uses different IDs, the same script could end up changing the wrong biomes.

## Mod Compatibility

RTG works alongside many other mods. Most don't need any special setup, but mods that change Overworld generation may need extra configuration or cause conflicts. See below for known compatibility issues.

A mod can work alongside RTG without having special RTG terrain for its biomes. See [Biome Support](#biome-support) for the mods whose biomes RTG knows how to generate.

### Conflicts and Things to Check

| Mod or combination | What to know |
| --- | --- |
| Wildycraft | Reported startup crash: [issue #291](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues/291#issuecomment-159646377). |
| TerraFirmaCraft | Doesn't work with RTG; it uses a very different approach to world generation. |
| TerrainControl / Biome Bundle | Cannot be combined with RTG to generate the same world. TerrainControl is a separate terrain generator, and the 1.7.10 version of Biome Bundle is a collection of settings and scripts for it. |
| Mariculture | Use **1.2.4.2a-5 or later** for Minecraft 1.7.10. This fixes the old chunk-flipping problem and is the minimum version required by RTG 1.1.1.7. |
| Underground Biomes Constructs | RTG's `UBC Boulders` setting controls whether UBC can override cobblestone boulders. |

## Updating Existing Worlds

Back up both the world and configuration before changing your setup. Keep a note of your Minecraft, RTG, Forge and biome-mod versions with the backup, and test a copy of the world first.

RTG won't regenerate the chunks you've already explored. If you change your generation settings or biome mods, you may see a seam where new terrain meets old terrain. For a fresh start with RTG 1.1.1.7, create a new world.

## Performance

[FastCraft](https://forum.industrial-craft.net/thread/10820-fastcraft/) is recommended for better performance, but it isn't required.

Leave Forge's **`dormantChunkCacheSize`** at its default of **`0`**. Players previously reported disappearing entities when changing this setting.

## Known Issues and Troubleshooting

### The World Does Not Look Like RTG

Check that the instance is loading the 1.7.10 RTG JAR, and that a new singleplayer world uses **Realistic**. For a server, check `level-type=RTG` and the world directory actually being loaded. Existing chunks will not change simply because RTG was installed.

### Biomes O' Plenty, Highlands or ATG Biomes Are Missing

Confirm that the biome mod is installed and that Climate Control or BiomeTweaker is configured for it. With BiomeTweaker, check the script inclusion and the pack's actual numeric biome IDs. Also check that you are testing newly generated terrain.

### “No realistic version of biome X”

This can happen when RTG encounters a biome it doesn't support, or a biome-ID conflict, while biome patching is disabled.

RTG 1.1.1.7's `Patch Biome ID` defaults to **1** (Plains). Setting it to **-1** disables the fallback and allows unsupported-biome failures to surface. The patch biome itself must exist and have RTG support.

Here's what to check:

1. If you're using Climate Control, make sure you have **0.5.beta45 or later**, for Minecraft 1.7.10.
2. Check that the biome is supported by your RTG release.
3. Check for biome-ID conflicts across all installed biome mods.
4. Disable unwanted or unsupported biomes using the biome mod's settings or a biome-selection tool where appropriate.
5. Inspect the biome registry using BiomeTweaker's output or the biome-ID export facility in the installed NotEnoughItems version.

When assigning biome IDs, avoid **128-167**, which are associated with vanilla's mutated biomes, and **255** if possible. Check the IDs already in use by your pack before picking a new one.

Changing biome IDs in an existing world can alter how its saved biome data is interpreted. Investigate on a backup or new test world.

### Structure or Tree-Generation Crashes

If you run into a crash, include the full crash report, your mod list and your settings when reporting it. Check that you're running RTG **1.1.1.7**.

Leave **Crash on Structure Exceptions** at its default of `false` unless you're investigating a problem and have been asked to change it. It's a debugging setting, not a performance tweak.

## Frequently Asked Questions

### Does RTG Add Blocks, Items, Mobs, Biomes or Dimensions?

No. It generates terrain for existing Overworld biomes. Other installed mods can still add their own content.

### Does It Change the Nether or End?

RTG's terrain generator is for the Overworld. It does not supply replacement Nether or End terrain.

### How Do I Disable a Biome or Change Its Weight or Size?

Use the biome mod's own settings where available, or Climate Control / BiomeTweaker. RTG's biome surface and decoration settings serve a different purpose from selecting which biomes generate.

### Can I Use RTG on a Server Without Requiring It on Clients?

Yes, subject to the requirements of the server's other mods. See [Installation](#installation).

### Can I Use Modern RTG Configuration or Workbench?

No, those are for newer Minecraft versions. For 1.7.10, use the configuration files described on this page. You don't need PinkLib or Workbench.

### Is Another 1.7.10 Update Planned?

Development is focused on newer Minecraft versions, so there are no further updates planned for RTG 1.7.10. If you run into trouble, you're welcome to ask the community on [Discord](https://discord.gg/rVAhxRxtB2). Someone may already have a workaround.

## Reporting Problems

Search the [issue tracker](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues) for an existing report first. Clearly identify the problem as **Minecraft 1.7.10 / legacy RTG**, since the same repository now also hosts modern development.

Include:

- Minecraft, Forge, RTG and relevant mod versions.
- Whether this is singleplayer or a dedicated server.
- A complete crash report and relevant log output, with private information removed.
- The seed, coordinates and screenshots for generation problems.
- Whether the world was newly created or upgraded, and its previous RTG version if known.
- Relevant RTG and biome-selection configuration.
- Steps to reproduce, and whether it occurs with a smaller mod set.

For questions and community help, join the [RTG Discord](https://discord.gg/rVAhxRxtB2). For bug reports, use [GitHub Issues](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues). Please mention that you're using Minecraft 1.7.10 and include your RTG version.

## Mod Packs and Licence

You're welcome to include RTG in your mod pack. Please link to [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation) so players can find installation help and information about the mod.

RTG is licensed under [GNU GPL version 3](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/1.7.10-1.1.1.7/LICENSE.txt). Preserve the release's licence and attribution material when redistributing it.

## Credits and Further Reading

This version of RTG was developed by Team RTG and its [contributors](https://github.com/whichonespink44/Realistic-Terrain-Generation/graphs/contributors?all=1).

- [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation)
- [RTG 1.1.1.7 release notes](https://github.com/whichonespink44/Realistic-Terrain-Generation/releases/tag/1.7.10-1.1.1.7)
- [Source code for this release](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7)
- [Example RTG configuration](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/config/RTG)
- [Example BiomeTweaker configurations](https://github.com/whichonespink44/Realistic-Terrain-Generation/tree/1.7.10-1.1.1.7/etc/biometweaker)
- [Discord](https://discord.gg/rVAhxRxtB2)
