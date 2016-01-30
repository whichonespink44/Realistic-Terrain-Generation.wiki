# This page contains outdated information. It is no longer accurate as of RTG 0.5.0.

----------

[RTG 0.0.16](https://github.com/Team-RTG/Realistic-Terrain-Generation/releases/download/v0.0.16/RTG-1.7.10-0.0.16.jar) introduced a new biome weighting system, which includes the ability to choose the size of biomes.

Because the new weighting system differs from the way most other mods handle biome size & weighting, this page was created to hopefully explain exactly how it works.

**TL;DR** - The `"Size of Biomes"` [setting](https://github.com/Team-RTG/Realistic-Terrain-Generation/blob/master/config/RTG/rtg.cfg#L8-L9) acts as a multiplier for the weight of each biome. The higher the multiplied weight, the greater the chance that the biome will generate bigger & more frequently.


***

For those of you who would like to know a little more about how the systems works, please read on...

**How does RTG's new biome size & weighting system work?**

Well... first, it's probably worth mentioning that RTG's biome generation system works much differently than most other biome-adding and terrain-altering mods. Most of those mods make use of Minecraft's "GenLayer" system, which is a method of world generation whereby the world is built layer-by-layer, starting with the whole world being covered in ocean, then filled up with continents & islands, climate regions, and eventually ending up being populated with fully-decorated biomes.

But RTG doesn't use that system.

**So what system does it use?**

RTG effectively starts with a void world and places biomes into it as if it were putting together an infinite jigsaw puzzle, depicting a world that is pre-determined by randomly-generated noise algorithms.

**So the biomes are the pieces of the jigsaw puzzle?**

Exactly. Using the infinite jigsaw puzzle metaphor, you can think of the biomes as the pieces of the puzzle. The weight settings (found in the [biomes](https://github.com/Team-RTG/Realistic-Terrain-Generation/tree/master/config/RTG/biomes) config folder) determine how many pieces for each biome are available. But contrary to its name, the `"Size of Biomes"` setting in _[rtg.cfg](https://github.com/Team-RTG/Realistic-Terrain-Generation/blob/master/config/RTG/rtg.cfg)_ does _**not**_ determine the size of the pieces, but rather it acts as a multiplier on the various weight settings, effectively increasing the number of pieces available for that biome. This means that the `"Size of Biomes"` setting does _**not**_ make all of the biomes the same size, as you might expect. It simply acts as a multiplier for the weight of each biome. So the higher the multiplied weight, the greater the chance that the biome will generate bigger & more frequently.

**So why use the `"Size of Biomes"` setting at all?**

It's complicated... but basically, RTG starts to fall apart if the number of pieces are too disproportional. For example, using the previous weighting system, it was possible to set the weight of your favourite biomes to `100`, and all the other biomes to `1`. But behind the scenes, what would happen is... RTG would need to find a piece of the puzzle that had a certain temperature, with a certain type of noise, and a certain type of border, and so on... but it would only have a couple of pieces to choose from, if it had any at all. And if it couldn't find the piece that it needed, it would just choose one at random and force it into the puzzle. This forcing of pieces into the puzzle would manifest itself as tiny biomes scattered across a huge mass of land, or the [corruption of chunk borders](http://i.imgur.com/LzrA01L.png).

![](http://i.imgur.com/LzrA01L.png)

So now... in order to prevent all of that from happening, RTG uses the `"Size of Biomes"` setting to help make sure there are always enough pieces for any given part of the jigsaw puzzle.

Unfortunately, the new system isn't perfect, so you still might experience some odd generation... but it's a lot better than it was.