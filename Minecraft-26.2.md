# RTG for Minecraft 26.2

Ready to try modern RTG? This guide covers installing it, choosing your world settings and getting started with a new world.

**RTG 8.x** is the modern official RTG release line, developed by WhichOnesPink for **Minecraft 26.2**, with **Fabric, NeoForge and Forge** support. It gives the Overworld more varied landscapes using existing biomes and blocks. It doesn't add new blocks, items, mobs or biomes, and its world preset retains normal Nether and End generation.

This page covers **RTG 8.0.0-alpha.3** for Minecraft 26.2. RTG is currently in **alpha**. Terrain, biome placement, surfaces, decorations and settings are still being refined.

**Use fresh, disposable worlds only. Do not use this release for a world you intend to keep.** World-generation consistency and compatibility with future alpha versions are not guaranteed.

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

See [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation) for the project and [GitHub Releases](https://github.com/whichonespink44/Realistic-Terrain-Generation/releases) for published builds. Check that the download explicitly supports **Minecraft 26.2** and your chosen loader. Older releases on that page are for older Minecraft versions.

[PinkLib](https://github.com/whichonespink44/PinkLib/releases) is a separate required download. Choose its Minecraft 26.2 build for the same loader as RTG.

Install the runtime JAR for your loader. Common and sources JARs are development artifacts and do not belong in the `mods` folder.

## Requirements

Use **Minecraft 26.2** and **Java 25**. Choose one loader:

| Loader | Required components |
|---|---|
| Fabric | Fabric Loader 0.19.3 or newer, Fabric API for Minecraft 26.2, and PinkLib for Minecraft 26.2 and Fabric. |
| NeoForge | NeoForge 26.2.0.90 or newer, and PinkLib for Minecraft 26.2 and NeoForge. |
| Forge | Forge 26.2-65.1.3 or newer, and PinkLib for Minecraft 26.2 and Forge. |

Use **PinkLib 0.3.2 for Minecraft 26.2** with RTG 8.0.0-alpha.3. Fabric API is needed only on Fabric. Do not mix loader builds or install multiple RTG JARs in one instance.

## Installation

### Singleplayer

1. Install your chosen loader for Minecraft 26.2 and launch that instance once.
2. Close Minecraft.
3. Put the matching RTG and PinkLib JARs in the instance's `mods` folder.
4. On Fabric, also install Fabric API for Minecraft 26.2.
5. Launch Minecraft and create a **new, disposable world**.
6. Select **RTG** in the **World Type** selector.
7. Open **World Settings** if you want to adjust the generation preset or world layout.
8. Create the world and explore. Treat any builds as disposable during alpha.

No Workbench installation or extra world-generation pack is needed to play with RTG's supplied preset. Installing RTG does not convert an existing world.

### Multiplayer Servers (SMP)

1. Set up your chosen loader for Minecraft 26.2. Install the matching RTG and PinkLib JARs and, on Fabric, Fabric API.
2. With the server stopped, back up any existing worlds and configuration.
3. In `server.properties`, set the world type to RTG:

   ```properties
   level-type=rtg:rtg
   ```

4. Set `level-name` to an unused world directory name, such as `rtg-setup`. Start the server once to generate RTG's configuration files, then stop it cleanly. This first start may also generate a world in that directory.
5. If you want to change the generation defaults, edit `config/rtg/worldgen.json5` while the server is stopped.
6. Before creating your disposable test world, change `level-name` to another unused directory name, such as `rtg-test`. This ensures the world is created with your chosen defaults instead of reusing the first-start world.
7. Start the server and check the terrain and settings. Any multiplayer testing or builds should use this disposable world; do not start a long-term server world during alpha.

The first-start world can stay in its separate directory until you are happy with the final setup. Do not reuse an existing world directory expecting new defaults to replace that world's saved settings.

Changing `level-type` does not convert an existing world or regenerate its chunks.

### Do players need RTG installed?

**RTG can run on the server only.** Players do not need RTG or PinkLib on their clients to join an otherwise compatible server using vanilla biomes and blocks. Other installed mods may still require matching client mods, especially when they add blocks or biomes.

Players without RTG can see the server's biome colours. Installing RTG on the client also provides its settings screen, local colour overrides and RTG-specific grass variation.

## Biome Support

RTG includes vanilla Overworld biome generation. Optional biome integrations include:

| Mod | RTG integration |
|---|---|
| [Biomes O' Plenty](https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty) | Supported on Fabric, NeoForge and Forge. Install BOP separately with its own dependencies. |
| [Wilder Wild](https://modrinth.com/mod/wilder-wild) | Surface biome placement on Fabric and NeoForge, retaining the mod's surfaces, decorations and configured vanilla-biome changes. Install FrozenLib as required by Wilder Wild. |
| [Promenade](https://modrinth.com/mod/promenade) | Supported on Fabric through RTG's Biolith adapter. Install matching versions and their dependencies. |
| [Terrestria](https://modrinth.com/mod/terrestria) | Supported on Fabric through RTG's Biolith adapter. Install matching versions and their dependencies. |

Use versions intended for Minecraft 26.2 and your loader. Modern RTG's BOP integration does not require BiomeTweaker or Geographicraft. Wilder Wild does not require Biolith or TerraBlender for its RTG integration.

RTG also has a TerraBlender integration that can use compatible mods' biome-placement preferences as a starting point. That does not guarantee complete support for every biome, surface, decoration or structure from another mod.

## Configuration

With RTG installed on your client, open the settings with:

```text
/rtg config
```

On Fabric, the settings are also available through Mod Menu if it is installed. The command opens a client screen; it is not available on clients without RTG.

### World-creation settings

Choose **RTG**, then open **World Settings** before creating a world. **Gameplay-friendly** is the default generation preset. **Director's Cut** uses more restrictive surface treatment.

Both presets use RTG terrain. Gameplay-friendly allows azalea trees, exposed sulfur springs, normal Trail Ruins, ruined portals and cave entrances that Director's Cut restricts. World layout, biome colours and addon settings are separate from the preset.

### Which settings affect which world?

| Section | What it controls |
|---|---|
| **World Layout Defaults** | Initial layout for new worlds, including biome region size, continental size, land/ocean balance and river spacing. |
| **New World Defaults** | Generation restrictions for future worlds, plus instance-wide biome exclusions and the fallback biome. |
| **Current World** | Saved generation restrictions for the connected RTG world. Reopen the world or restart the server after saving. |
| **Biome Colours** | Global, mod-wide and individual biome colour preferences, with an in-world preview. |
| **Client** | Client rendering and diagnostic preferences. |

Review and save your changes, then follow the screen's restart notices. Changing new-world defaults does not rewrite an existing world's saved layout. Current-world generation changes affect newly generated chunks after reopening or restarting, not terrain already explored.

Individual generation changes can produce a **Custom** preset. Resetting that section returns it to the shipped Gameplay-friendly values.

On a server, operators with RTG installed on their client can save Current World settings. Other RTG clients can view them. Editing New World Defaults on a client changes that client's local defaults, not the server's files.

### Configuration files

| File | Purpose |
|---|---|
| `config/rtg/worldgen.json5` | World-creation defaults, generation policies and biome exclusions. |
| `config/rtg/biome-colours.json5` | Local colour preferences on a client, or server colour preferences on a dedicated server. |
| `config/rtg/client.json5` | Client rendering and diagnostic preferences. |
| `<world>/rtg/generation.json5` | Saved generation restrictions for that world. |

The files include explanations of their settings. Stop Minecraft or the server before editing startup settings directly, and keep backups. Editing a world's generation file takes effect after reopening or restarting.

Local colour changes can apply without regenerating terrain. Dedicated-server colour changes require a restart and are sent when players connect. Explicit local colour preferences take priority over the server's preferences for the same properties.

## Mod Compatibility

Start with RTG and its required dependencies, then add optional world-generation mods in small groups. Mods that replace the same terrain or biome-generation systems can conflict.

Biome support does not automatically guarantee that every structure, decoration or feature from another mod works as intended. Check the mod's own dependencies and loader support too.

## Updating Existing Worlds

**Use fresh, disposable worlds only. Do not use this release for a world you intend to keep.** World-generation consistency and compatibility with future alpha versions are not guaranteed.

Read the release notes before updating. Keep backups of test worlds and configuration if you need them for investigating issues; backups do not make alpha worlds suitable for long-term play.

1. Close Minecraft or stop the server.
2. Back up the world and its RTG settings, plus `config/rtg/`.
3. Replace the RTG JAR with the matching loader build. Do not leave an older copy installed alongside it.
4. Update required dependencies if the release calls for it.
5. Create a fresh, disposable world to test the new build. Do not load a world you intend to keep.

Existing chunks are not regenerated by an update. New generation can meet older terrain at visible boundaries. Explicit configuration choices can survive upgrades, so an existing installation may differ from a fresh installation's defaults.

Do not copy legacy RTG configuration into modern RTG or assume that a legacy RTG world can be upgraded to this version.

## Performance

Generating new terrain takes more work than travelling through existing chunks. If exploration causes pauses, try reducing render distance or the server's view distance, and compare with fewer optional world-generation mods.

RTG's normal performance optimisations are enabled by default. No special JVM arguments are needed to enable them. Back up a world before using a pregenerator or another world-management tool.

When comparing results, use the same seed, settings and route in fresh test worlds. A second visit to already generated terrain does not measure the same workload.

## Known Issues and Troubleshooting

### RTG is missing from the world types

Check that RTG and PinkLib match Minecraft 26.2 and your loader. On Fabric, check that Fabric API is installed. Read the log for dependency or loading errors.

### The world looks like normal Minecraft

Check that you selected **RTG** when creating a new world. On a server, check `level-type=rtg:rtg` and which world directory is being loaded. Installing RTG does not change an existing world's generator.

### A saved change does not affect the terrain

Check whether you changed New World Defaults or Current World, follow any restart notice, and explore newly generated chunks. Existing terrain is not rebuilt by saving settings.

### Colours look different between players

Local colour preferences can override server preferences. Check each client's Biome Colours settings. RTG-specific grass variation needs RTG installed on the client.

### Optional biomes are missing

Check the optional mod's loader, Minecraft version and dependencies. Check biome exclusions and any generation switches provided by that mod, then restart and test a new world.

### A mod combination crashes or generates strange terrain

Keep the crash report and log. Test a new world with RTG and its required dependencies alone, then add optional mods back in groups. Record the seed, coordinates and relevant settings.

## Frequently Asked Questions

### Does RTG add biomes, blocks, items or mobs?

No. RTG uses existing biomes and blocks. Optional mods may add their own content.

### Can I use RTG without biome mods?

Yes. Optional biome mods are not required for RTG's supplied world preset.

### Does RTG replace the Nether or End?

Its supplied world preset retains normal Nether and End generation.

### Do I need Workbench?

No. Workbench is a development tool for authoring RTG content. It is not needed to play and is not included in normal runtime JARs.

### Can I change settings on a dedicated server?

Yes. Operators with RTG on their client can edit supported Current World settings through the settings screen. Server owners can also stop the server and edit its configuration files. Restart when required.

### Can I use a seed from normal Minecraft?

Yes, but expect different terrain. Generation also depends on the RTG build, settings and installed mods.

## Reporting Problems

Use [GitHub Issues](https://github.com/whichonespink44/Realistic-Terrain-Generation/issues) to report a reproducible problem, or join the [Discord](https://discord.gg/rVAhxRxtB2) for questions and discussion.

Include:

- Minecraft, RTG, Java and loader versions.
- PinkLib, Fabric API where applicable, and the rest of the mod list.
- Whether the problem occurs in singleplayer or on a server.
- Steps to reproduce it, including relevant settings and data packs.
- The seed, dimension, coordinates and biome for generation problems.
- What you expected and what happened instead.
- The full crash report and relevant log, with private information removed.
- Whether the problem still occurs with only RTG and its required dependencies.

For performance problems, include render and simulation distances and whether the affected chunks were being generated for the first time.

## Mod Packs and Licence

You're welcome to include RTG in your mod pack. Link to [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation) so players can find installation help and project information. Make the alpha status clear and include the required dependencies.

RTG is licensed under the **GNU General Public License v3.0**. See the [licence](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/main/LICENSE.txt) and [third-party notices](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/main/THIRD_PARTY_NOTICES.md) for the applicable terms and component attribution.

## Credits and Further Reading

Modern RTG is developed by WhichOnesPink and builds on the work of Team RTG and its [contributors](https://github.com/whichonespink44/Realistic-Terrain-Generation/graphs/contributors?all=1).

- [RTG on GitHub](https://github.com/whichonespink44/Realistic-Terrain-Generation)
- [Configuration documentation](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/main/docs/CONFIGURATION.md)
- [Performance troubleshooting](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/main/docs/PERFORMANCE_TROUBLESHOOTING.md)
- [Workbench development guide](https://github.com/whichonespink44/Realistic-Terrain-Generation/blob/main/docs/WORKBENCH.md)
- [Discord](https://discord.gg/rVAhxRxtB2)
