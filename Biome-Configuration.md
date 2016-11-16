# Biome Configuration

_(An explanation of all the modifications in this section is given in the 'exposition' section of this tutorial)_

In the instance's named folder will be a folder named 'config'. Within this folder will be sub-folders and various files which one can modify. The following will use Notepad++ to configure the files.

Locate the 'GeographiCraft' folder and open the 'geographicraft.cfg' file in the folder with Notepad++.

Firstly, scroll down and located the 'external biomes' section, then copy/paste the biome names below.

```
# Comma-delimited list of externalBiome Names. No quotes or line returnsYou will have to reload Minecraft after changing this.Names not in the list aren't removed from the configs but they have no effect
S:externalBiomeNames=Blue Ridge Forest,Blue Ridge Hills,Blue Ridge Mountains,Autumn Blue Ridge Forest,Autumn Blue Ridge Hills,Autumn Blue Ridge Mountains,Blue Ridge Beach,Blue Ridge River,Desert M,Mesa Plateau M
```

Next check that the appropriate settings are identical to the ones below.

```
"climate incidences" {
    # relative incidence of cool zones like forest/plains/hills/taiga/roofed forest
    I:"Cool Zone Incidence"=1

    # relative incidence of hot zones like savanna/desert/plains/mesa
    I:"Hot Zone Incidence"=1

    # relative incidence of snowy zones
    I:"Snowy Zone Incidence"=1

    # relative incidence of warm zones like forest/plains/hills/jungle/swamp
    I:"Warm Zone Incidence"=1
}
```

```

"climate zone parameters" {
    # True freezes oceans in snowy latitudes. Only used with latitudinal climates.
    B:"Frozen Icecaps"=false

    # half the climate zone size from vanilla, unless quartering
    B:"Half Zone Size"=false

    # Place mountains in chains
    B:"Mountains in Mountain Chains"=false

    # quarter the climate zone size from vanilla
    B:"Quarter Zone Size"=false

    # ignore climate zones altogether
    B:"Random Biomes"=false

    # Number of climate zones to shift the band from the default of the warm - to - cool transition at 0. Positive numbers shift the bands up.
    I:bandedClimateOffset=0

    # Width of banded climates (climate depends on latitude). 0 or less for normal rules. Width is in terms of climate zones, whatever they are
    I:bandedClimateWidth=4

    # X offset for initial spawn search in blocks
    I:xSpawnOffset=0

    # Z offset for initial spawn search in blocks
    I:zSpawnOffset=4500
}

```

```

"ocean control parameters" {
    # frequency of large continent seeds, about 8000x16000
    I:"Incidence of Continents,Large"=50

    # frequency of medium continent seeds, about 4000x8000
    I:"Incidence of Continents,Medium"=150

    # frequency of small continent seeds, about 2000x4000
    I:"Incidence of Continents,Small"=100

    # frequency of large island seeds, about 500x1000
    I:"Incidence of Islands,Large"=0

    # frequency of medium island seeds, about 250x500, but they tend to break up into archipelagos
    I:"Incidence of Islands,Medium"=0

    # True mostly stops landmasses merging.With default settings you will get an oceanic world if true and a continental world if false
    B:SeparateLandmasses=true
}

```

```

vanillabiomeclimates {
    S:"Birch Forest Hills M climate"=DEFAULT
    S:"Birch Forest Hills climate"=DEFAULT
    S:"Birch Forest M climate"=DEFAULT
    S:"Birch Forest climate"=Cool
    S:"Cold Taiga Hills climate"=DEFAULT
    S:"Cold Taiga M climate"=DEFAULT
    S:"Cold Taiga climate"=Snowy
    S:"Desert Hills climate"=DEFAULT
    S:"Desert M climate"=DEFAULT
    S:"Desert climate"=Hot
    S:"Extreme Hills M climate"=DEFAULT
    S:"Extreme Hills climate"=Snowy
    S:"Extreme Hills+ M climate"=DEFAULT
    S:"Extreme Hills+ climate"=DEFAULT
    S:"Flower Forest climate"=DEFAULT
    S:"Forest Hills climate"=DEFAULT
    S:"Forest climate"=Cool
    S:"Ice Mountains climate"=DEFAULT
    S:"Ice Plains Spikes climate"=DEFAULT
    S:"Ice Plains climate"=Snowy
    S:"Jungle Hills climate"=DEFAULT
    S:"Jungle M climate"=DEFAULT
    S:"Jungle climate"=Hot
    S:"Mega Spruce Taiga climate"=DEFAULT
    S:"Mega Taiga Hills climate"=DEFAULT
    S:"Mega Taiga climate"=Snowy
    S:"Mesa (Bryce) climate"=DEFAULT
    S:"Mesa Plateau F M climate"=DEFAULT
    S:"Mesa Plateau F climate"=Hot
    S:"Mesa Plateau M climate"=DEFAULT
    S:"Mesa Plateau climate"=Hot
    S:"Mesa climate"=DEFAULT
    S:"Mushroom Island climate"=DEFAULT
    S:"Plains climate"=Warm
    S:"Roofed Forest M climate"=DEFAULT
    S:"Roofed Forest climate"=Warm
    S:"Savanna M climate"=DEFAULT
    S:"Savanna Plateau M climate"=DEFAULT
    S:"Savanna Plateau climate"=DEFAULT
    S:"Savanna climate"=Hot
    S:"Sunflower Plains climate"=DEFAULT
    S:"Swampland M climate"=DEFAULT
    S:"Swampland climate"=Cool
    S:"Taiga (snowless) M climate"=DEFAULT
    S:"Taiga (snowless) climate"=Cool
    S:"Taiga Hills climate"=DEFAULT
}

```

```

vanillabiomeincidences {
    I:"Birch Forest Incidence"=10
    I:"Cold Taiga Incidence"=10
    I:"Desert Incidence"=20
    I:"Extreme Hills Incidence"=10
    I:"Forest Incidence"=10
    I:"Ice Plains Incidence"=10
    I:"Jungle Incidence"=10
    I:"Mega Taiga Incidence"=10
    I:"Mesa Plateau F Incidence"=5
    I:"Mesa Plateau Incidence"=0
    I:"Plains Incidence"=10
    I:"Roofed Forest Incidence"=10
    I:"Savanna Incidence"=10
    I:"Swampland Incidence"=10
    I:"Taiga (snowless) Incidence"=10
}

```

Now exit the geographicraft.cfg and open the 'biomesoplentyInCC.cfg' file.

Ensure the settings within are identical to the ones listed.

```

bopclimates {
    S:"Alps climate"=Cool
    S:"Bamboo Forest climate"=WARM
    S:"Bayou climate"=Hot
    S:"Bog climate"=COOL
    S:"Boreal Forest climate"=COOL
    S:"Brushland climate"=DEFAULT
    S:"Chaparral climate"=WARM
    S:"Cherry Blossom Grove climate"=COOL
    S:"Cold Desert climate"=COOL
    S:"Coniferous Forest (Snow) climate"=DEFAULT
    S:"Coniferous Forest climate"=Cool
    S:"Coral Reef climate"=OCEAN
    S:"Crag climate"=MEDIUM
    S:"Dead Forest climate"=Snowy
    S:"Dead Swamp climate"=Snowy
    S:"Dense Forest climate"=COOL
    S:"Eucalyptus Forest climate"=WARM
    S:"Fen climate"=WARM
    S:"Flower Field climate"=Medium
    S:"Flower Island climate"=DEEP_OCEAN
    S:"Glacier climate"=Snowy
    S:"Grassland climate"=COOL
    S:"Gravel Beach climate"=DEFAULT
    S:"Grove climate"=COOL
    S:"Heathland climate"=Warm
    S:"Highland climate"=COOL
    S:"Kelp Forest climate"=OCEAN
    S:"Land of Lakes Marsh climate"=COOL
    S:"Land of Lakes climate"=COOL
    S:"Lavender Fields climate"=WARM
    S:"Lush Desert climate"=HOT
    S:"Lush River climate"=DEFAULT
    S:"Lush Swamp climate"=WARM
    S:"Mangrove climate"=Hot
    S:"Maple Woods climate"=COOL
    S:"Marsh climate"=COOL
    S:"Meadow climate"=COOL
    S:"Moor climate"=COOL
    S:"Mountain Foothills climate"=Hot
    S:"Mountain climate"=Hot
    S:"Mystic Grove climate"=MEDIUM
    S:"Oasis climate"=Hot
    S:"Ominous Woods climate"=COOL
    S:"Orchard climate"=MEDIUM
    S:"Origin Valley climate"=MEDIUM
    S:"Outback climate"=HOT
    S:"Overgrown Cliffs climate"=Hot
    S:"Prairie climate"=WARM
    S:"Quagmire climate"=DEFAULT
    S:"Rainforest climate"=WARM
    S:"Redwood Forest climate"=COOL
    S:"Sacred Springs climate"=MEDIUM
    S:"Savanna Plateau (Sub-Biome) climate"=DEFAULT
    S:"Savanna climate"=DEFAULT
    S:"Seasonal Forest climate"=COOL
    S:"Seasonal Spruce Forest (Sub-Biome) climate"=DEFAULT
    S:"Shield climate"=COOL
    S:"Shore climate"=DEFAULT
    S:"Shrubland climate"=COOL
    S:"Sludgepit climate"=WARM
    S:"Snowy Coniferous Forest climate"=SNOWY
    S:"Snowy Forest climate"=SNOWY
    S:"Steppe climate"=Cool
    S:"Temperate Rainforest climate"=WARM
    S:"Tropical Islands climate"=Hot
    S:"Tropical Rainforest climate"=HOT
    S:"Tundra climate"=SNOWY
    S:"Volcanic Island climate"=DEEP_OCEAN
    S:"Wasteland climate"=HOT
    S:"Wetland climate"=Cool
    S:"Woodland climate"=WARM
    S:"Xeric Shrubland climate"=HOT
}


bopincidences {
    I:"Alps Incidence"=10
    I:"Bamboo Forest Incidence"=10
    I:"Bayou Incidence"=4
    I:"Bog Incidence"=5
    I:"Boreal Forest Incidence"=10
    I:"Chaparral Incidence"=10
    I:"Cherry Blossom Grove Incidence"=3
    I:"Cold Desert Incidence"=10
    I:"Coniferous Forest Incidence"=10
    I:"Coral Reef Incidence"=0
    I:"Crag Incidence"=0
    I:"Dead Forest Incidence"=5
    I:"Dead Swamp Incidence"=5
    I:"Dense Forest Incidence"=10
    I:"Eucalyptus Forest Incidence"=0
    I:"Fen Incidence"=10
    I:"Flower Field Incidence"=5
    I:"Flower Island Incidence"=0
    I:"Grassland Incidence"=0
    I:"Grove Incidence"=10
    I:"Heathland Incidence"=10
    I:"Highland Incidence"=10
    I:"Kelp Forest Incidence"=0
    I:"Land of Lakes Incidence"=0
    I:"Land of Lakes Marsh Incidence"=10
    I:"Lavender Fields Incidence"=5
    I:"Lush Desert Incidence"=0
    I:"Lush Swamp Incidence"=0
    I:"Mangrove Incidence"=4
    I:"Maple Woods Incidence"=10
    I:"Marsh Incidence"=10
    I:"Meadow Incidence"=10
    I:"Moor Incidence"=10
    I:"Mountain Foothills Incidence"=10
    I:"Mountain Incidence"=10
    I:"Mystic Grove Incidence"=0
    I:"Ominous Woods Incidence"=0
    I:"Orchard Incidence"=0
    I:"Origin Valley Incidence"=0
    I:"Outback Incidence"=5
    I:"Overgrown Cliffs Incidence"=0
    I:"Prairie Incidence"=10
    I:"Rainforest Incidence"=0
    I:"Redwood Forest Incidence"=0
    I:"Sacred Springs Incidence"=0
    I:"Seasonal Forest Incidence"=10
    I:"Shield Incidence"=10
    I:"Shrubland Incidence"=10
    I:"Sludgepit Incidence"=5
    I:"Snowy Coniferous Forest Incidence"=10
    I:"Snowy Forest Incidence"=10
    I:"Steppe Incidence"=7
    I:"Temperate Rainforest Incidence"=5
    I:"Tropical Islands Incidence"=3
    I:"Tropical Rainforest Incidence"=0
    I:"Tundra Incidence"=10
    I:"Volcanic Island Incidence"=0
    I:"Wasteland Incidence"=10
    I:"Wetland Incidence"=5
    I:"Woodland Incidence"=0
    I:"Xeric Shrubland Incidence"=10
}

```

Exit the Geographicraft folder and locate the 'BiomeTweaker' folder; inside will be  an 'ExampleTweaks' file, rename this to 'tweaks'. Open the 'Tweaks' file and delete all the code inside and then paste the following code in.

```

jungleBiome = forBiomes(21)
jungleBiome.set("foliageColor", 8628033)
jungleBiome.set("grassColor", 8628033)

jungleedgeBiome = forBiomes(23)
jungleedgeBiome.set("foliageColor", 8628033)
jungleedgeBiome.set("grassColor", 8628033)

jungle_MBiome = forBiomes(149)
jungle_MBiome.set("foliageColor", 8628033)
jungle_MBiome.set("grassColor", 8628033)

jungleedge_MBiome = forBiomes(151)
jungleedge_MBiome.set("foliageColor", 8628033)
jungleedge_MBiome.set("grassColor", 8628033)

junglehillsBiome = forBiomes(22)
junglehillsBiome.set("foliageColor", 8628033)
junglehillsBiome.set("grassColor", 8628033)

mountainfoothillsBiome = forBiomes(101)
mountainfoothillsBiome.set("grassColor", 9869899)
mountainfoothillsBiome.set("topBlock", "minecraft:sand")

tropicalislandBiome = forBiomes(108)
tropicalislandBiome.set("foliageColor", 8628033)
tropicalislandBiome.set("grassColor", 8628033)

```

Next, exit the BiomeTweaker folder and locate the 'biomesoplenty' folder; inside will be another folder named 'biomes', open this. 

Here we will create two files that will modify BOP's biomes, to do this open notepad++ and create a fresh page. Post the code in below then save the file as 'mountain_foothills.json', make sure to give it a .json tag with the drop-down menu.

```

{
    "generators":
    {
        "trees":
        {
            "generators":
            {
                "oak":
                {
                    "weight": 0
                }
            }
        }
    }
}

```

Now repeat the previous process, but name the file 'mountain_peaks.json' and paste the code below.

```

{
    "generators":
    {
        "trees":
        {
            "amountPerChunk": 0
        }
    }
}

```

Locate the RTG folder in the config folder; open this and then open the 'RTG.cfg' file. 

Run through the file and make sure all the information is identical to the ones below like before.

```

dunes {
    # This setting controls the height of both sand dunes and snow dunes.
    # Higher values = taller dunes.
    #  [range: 1 ~ 12, default: 4]
    I:"Height of Dunes"=3
}

```

```

"flowing liquids" {
    # Must be set to TRUE for the other flowing liquid settings to have any effect.
    # If FALSE, RTG won't interfere with flowing liquid generation at all.
    # (Flowing liquids are the water/lava streams that generate on the sides of hills and mountains.)
    #  [default: true]
    B:"Enable Flowing Liquid Modifications"=true

    # 1/x chance that a lava stream will generate on the side of a hill or mountain.
    # 0 = Never generate; 1 = Always generate if possible; 2 = 50% chance; 4 = 25% chance
    #  [range: 0 ~ 2147483647, default: 200]
    I:"Flowing Lava Chance"=0

    # 1/x chance that a water stream will generate on the side of a hill or mountain.
    # 0 = Never generate; 1 = Always generate if possible; 2 = 50% chance; 4 = 25% chance
    #  [range: 0 ~ 2147483647, default: 200]
    I:"Flowing Water Chance"=0
}

```

```

plateaus {
    # The block to use for Mesa & Savanna plateau gradients. Defaults to stained hardened clay.
    # This can be any block, but it works best with blocks that have multiple colours, such as stained hardened clay.
    # The various 'meta' options in this section will use this block to configure the plateau gradients.
    #  [default: minecraft:stained_hardened_clay]
    S:"Gradient Plateau Block ID"=minecraft:stained_hardened_clay

    # Comma-separated list of meta values for the gradient plateau blocks used in the Mesa Bryce biome.
    # -1 = Plateau block; 0-15 = Plateau gradient block
    # 0 = White; 1 = Orange; 2 = Magenta; 3 = Light Blue; 4 = Yellow; 5 = Lime; 6 = Pink; 7 = Gray
    # 8 = Light Gray; 9 = Cyan; 10 = Purple; 11 = Blue; 12 = Brown; 13 = Green; 14 = Red; 15 = Black
    #  [default: -1,-1,0,1,0,0,0,14,0,8,0,1,8,0,-1,0,14,0,0,14,0,0,8]
    S:"Gradient Plateau Block Meta Values (Mesa Bryce)"=-1,-1,0,1,0,0,0,14,0,8,0,1,8,0,-1,0,14,0,0,14,0,0,8

    # Comma-separated list of meta values for the gradient plateau blocks used in the Mesa biome variants (doesn't include Mesa Bryce).
    # -1 = Plateau block; 0-15 = Plateau gradient block
    # 0 = White; 1 = Orange; 2 = Magenta; 3 = Light Blue; 4 = Yellow; 5 = Lime; 6 = Pink; 7 = Gray
    # 8 = Light Gray; 9 = Cyan; 10 = Purple; 11 = Blue; 12 = Brown; 13 = Green; 14 = Red; 15 = Black
    #  [default: 0,1,8,14,1,8]
    S:"Gradient Plateau Block Meta Values (Mesa)"=0,1,8,14,1,8

    # Comma-separated list of meta values for the gradient plateau blocks used in the Savanna biome variants.
    # -1 = Plateau block; 0-15 = Plateau gradient block
    # 0 = White; 1 = Orange; 2 = Magenta; 3 = Light Blue; 4 = Yellow; 5 = Lime; 6 = Pink; 7 = Gray
    # 8 = Light Gray; 9 = Cyan; 10 = Purple; 11 = Blue; 12 = Brown; 13 = Green; 14 = Red; 15 = Black
    #  [default: 0,0,0,0,8,8,12,12,8,0,8,12,12,8,12,8,0,0,8,12,12]
    S:"Gradient Plateau Block Meta Values (Savanna)"=12,12,12,12,12,12,12,12,12,12,12,12,12,12,12,12,12,12,12,12,12

    # An extra block to use for Mesa & Savanna plateau gradients. Defaults to hardened clay.
    # When configuring the various 'meta' options in this section, use a value of '-1' to reference this block.
    #  [default: minecraft:hardened_clay]
    S:"Plateau Block ID"=minecraft:hardened_clay

    # The meta value of the plateau block.
    #  [range: 0 ~ 15, default: 0]
    I:"Plateau Block Meta Value"=0

    # If set to TRUE, Savanna biome variants will mostly use stone/cobblestone instead of gradient blocks for cliffs and plateaus.
    # Savanna Plateau M will always use gradient blocks.
    #  [default: true]
    B:"Use stone for most Savanna biome variants"=true
}

```

```

ravines {
    # Must be set to TRUE for the other ravine settings to have any effect.
    # If FALSE, RTG won't interfere with ravine generation at all.
    # WARNING! Setting this to FALSE may result in unpredictable ravine generation.
    #  [default: true]
    B:"Enable Ravine Modifications"=true

    #  [default: false]
    B:"Enable Ravines"=true

    # This setting controls the number of ravines that generate.
    # LOWER values = MORE ravines & MORE lag. (50 = vanilla ravine frequency)
    #  [range: 1 ~ 100, default: 50]
    I:"Ravine Frequency"=50
}

```

```

"terrain shadowing" {
    # The block to use for desert terrain shadowing, typically seen on the cliffs of desert mountains. Defaults to stained hardened clay.
    #  [default: minecraft:stained_hardened_clay]
    S:"Desert shadow block ID"=minecraft:sandstone

    # The meta value of the shadow block for desert cliffs. Defaults to 0 (white).
    #  [range: 0 ~ 15, default: 0]
    I:"Desert shadow block meta value"=0

    # The block to use for stone terrain shadowing, typically seen on the cliffs of stone mountains. Defaults to stained hardened clay.
    #  [default: minecraft:stained_hardened_clay]
    S:"Stone shadow block ID"=minecraft:stained_hardened_clay

    # The meta value of the shadow block for stone cliffs. Defaults to 9 (cyan).
    #  [range: 0 ~ 15, default: 9]
    I:"Stone shadow block meta value"=9

    # Set this to TRUE to allow UBC to override desert shadowing.
    # This setting doesn't have any effect if UBC is not installed.
    #  [default: true]
    B:"UBC Mode (Desert)"=true

    # Set this to TRUE to allow UBC to override stone shadowing.
    # This setting doesn't have any effect if UBC is not installed.
    #  [default: true]
    B:"UBC Mode (Stone)"=true
}

```

Lastly, exit the 'RTG.cfg' file and open the 'biomes' folder in the same directory. 

Open the 'biomesoplenty.cfg' file and scroll down till you find the 'mountain peaks' and 'mountain foothills' sections.
 
Each one will contain a list of options, under 'mountain peaks' find the section below and make it identical.

```

 #  [default: true]
            B:"RTG Decoration: Logs"=true

            #  [default: ]
            S:"RTG Surface: Filler Block"=

            #  [default: ]
            S:"RTG Surface: Filler Block Meta"=

            #  [default: ]
            S:"RTG Surface: Top Block"=minecraft:sand

            #  [default: ]
            S:"RTG Surface: Top Block Meta"=0

```

Now do the same for the 'mountain foothills' section.

```

#  [default: true]
            B:"RTG Decoration: Logs"=true

            #  [default: ]
            S:"RTG Surface: Filler Block"=

            #  [default: ]
            S:"RTG Surface: Filler Block Meta"=

            #  [default: ]
            S:"RTG Surface: Top Block"=minecraft:sand

            #  [default: ]
            S:"RTG Surface: Top Block Meta"=0

```


Exit the file and in the same directory and find the 'vanilla.cfg' file; open this and find the 'desertm' section, make the appropriate changes as shown below.

```

#  [default: false]
            B:"Allow Volcanoes"=true

```

```

# 1/x chance that a volcano will generate if this biome has volcanoes enabled.
            # 1 = Always generate if possible; 2 = 50% chance; 4 = 25% chance
            # Set to -1 to use global setting. Set to 0 to disable volcanoes for this biome.
            #  [range: -1 ~ 2147483647, default: -1]
            I:"Volcano Chance"=75

```

Now find the 'jungle' section below and make the necessary changes.

```

# 1/x chance that a volcano will generate if this biome has volcanoes enabled.
            # 1 = Always generate if possible; 2 = 50% chance; 4 = 25% chance
            # Set to -1 to use global setting. Set to 0 to disable volcanoes for this biome.
            #  [range: -1 ~ 2147483647, default: 96]
            I:"Volcano Chance"=75
        }

```

Once all of the above changes have been made, as well as the ones featured in 'Part 2- General Config Changes' you need to launch minecraft. 

Once the game is at the main menu, exit and go back to the 'GeographiCraft' folder in the 'Configs' folder. Open the 'geographicraft.cfg' file and you should see a list of external biomes, change the values to the ones shown below.

Note that the external biomes ID's might be different to the ones below (the list will set them all to -1, which disables them). To allocate the correct biome ID's, go to the 'fml-client-latest' file in the 'logs' folder and use the 'find' option in Notepad++ (binoculars icon) to search for 'RTG'. Working from the top click next until you see a list like the one below. This list will display each biomes ID.

```

[09:59:33] [Client thread/INFO] [FML/RTG]: [RTG-INFO] Found biome (0) Ocean from net.minecraft.world.biome.BiomeOcean with a Beach beach.
[09:59:33] [Client thread/INFO] [FML/RTG]: [RTG-INFO] Found biome (1) Plains from net.minecraft.world.biome.BiomePlains with a Beach beach.
[09:59:33] [Client thread/INFO] [FML/RTG]: [RTG-INFO] Found biome (2) Desert from net.minecraft.world.biome.BiomeDesert with a Beach beach.
[09:59:33] [Client thread/INFO] [FML/RTG]: [RTG-INFO] Found biome (3) Extreme Hills from net.minecraft.world.biome.BiomeHills with a Stone Beach beach.
[09:59:33] [Client thread/INFO] [FML/RTG]: [RTG-INFO] Found biome (4) Forest from net.minecraft.world.biome.BiomeForest with a Beach beach.
[09:59:33] [Client thread/INFO] [FML/RTG]: [RTG-INFO] Found biome (5) Taiga from net.minecraft.world.biome.BiomeTaiga with a Stone Beach beach.
[09:59:33] [Client thread/INFO] [FML/RTG]: [RTG-INFO] Found biome (6) Swampland from net.minecraft.world.biome.BiomeSwamp with a Beach beach.

```

(Ensure that the config values are identical to the ones below)

```

externalbiomeclimates {
    S:"Autumn Blue Ridge Forest climate"=Warm
    S:"Autumn Blue Ridge Hills climate"=Warm
    S:"Autumn Blue Ridge Mountains climate"=Warm
    S:"Blue Ridge Beach climate"=Warm
    S:"Blue Ridge Forest climate"=Warm
    S:"Blue Ridge Hills climate"=Warm
    S:"Blue Ridge Mountains climate"=Warm
    S:"Blue Ridge River climate"=Warm
    S:"Desert M climate"=Hot
    S:"Mesa Plateau M climate"=Hot
}


externalbiomeids {
    I:"Autumn Blue Ridge Forest ID"=43
    I:"Autumn Blue Ridge Hills ID"=44
    I:"Autumn Blue Ridge Mountains ID"=45
    I:"Blue Ridge Beach ID"=46
    I:"Blue Ridge Forest ID"=40
    I:"Blue Ridge Hills ID"=41
    I:"Blue Ridge Mountains ID"=42
    I:"Blue Ridge River ID"=47
    I:"Desert M ID"=130
    I:"Mesa Plateau M ID"=167
}


externalbiomeincidences {
    I:"Autumn Blue Ridge Forest Incidence"=10
    I:"Autumn Blue Ridge Hills Incidence"=10
    I:"Autumn Blue Ridge Mountains Incidence"=10
    I:"Blue Ridge Beach Incidence"=0
    I:"Blue Ridge Forest Incidence"=10
    I:"Blue Ridge Hills Incidence"=10
    I:"Blue Ridge Mountains Incidence"=10
    I:"Blue Ridge River Incidence"=10
    I:"Desert M Incidence"=10
    I:"Mesa Plateau M Incidence"=10
}

```   