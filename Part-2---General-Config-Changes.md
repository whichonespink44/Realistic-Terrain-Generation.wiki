# General Config Changes

Inside the instances named folder will be a folder named 'structures', open this and open the 'active' folder inside. Next place all the files int he link below in the folder.


[structure files](https://www.mediafire.com/folder/wgkxh3bkgd88h/active)

Now exit the folder, enter the 'config' folder and open the 'WTFOverworldGenConfig' file. scroll down and make sure the information below is identical.

```

trees {
    B:"Allow this mod to bypass normal tree generation, and do custom tree generation (required for the rest of the tree configs to have effect)"=false
    B:"Generate roots for vanilla, and mod added trees placed by this mods generator"=true
    I:"Percentage of trees generated that this mod will attempt to replace with custom big trees"=50
    B:"Replace RTG Birch trees with custom large poplar trees"=true
    D:"Scale for the simplex tree replacement- smaller values allow more mixing of tree types, larger values separate them out more"=3.0
}

```

Once again, exit and find the 'reccomplex.cfg' file, open this and copy the names below into the identical section.

```

# Resource Expression that will be applied to each loading structure, determining if it should be set to 'active'. [default: ]
S:structureGenerationMatcher=!GenericTreeSmall & !GenericTree & !GenericTreeHuge & !GenericTree1 & !GenericTree2 & !GenericTree3 & !GenericTree4 & !GenericTree5 & !GenericTree6 & !BirchTree & !BirchTree1 & !BirchTreeBig & !BirchTreeBig1 & !OakTree & !OakTreeBig & !OakTreeHuge & !BirchTreeBig1 & !FirTree & !FirTreeBig & !Basswood & !DeadTreeLarge & !DeadTreeLarge1 & !DeadTreeLarge2 & !DeadTreeLarge3 & !QuakingAspen & !WhiteWillowLarge & !Fiberpalm & !SavannaTree1 & !Mopane & !SavannaTree & !PeacefulCrypt & !BlazeSpawnerCrystal & !JungleTreeHuge & !StonePlantMound & !StonePlantMound1 & !StonePlantMound2 & !StonePlantMound3 & !StonePlantMound4 & !StoneBoulder & !StonePlantBoulder & !ClayWaterMound1 & !VillageForgeLarge & !VillageWoodMill & !UnnaturalCrater & !MonolythUnholy & !MonolythHoly & !BigPyramid & !SmallPyramid & !StoneLeafMound & !ClayWaterMound & !MysticalTree & !MysticalTree1 & !MysticalTree2 & !JokerTower & !ForestMaze

```

Also, ensure this option is the same as below.

```

# Global toggles that can be used in expressions. You can also add your own. Ex: 'treeLeavesDecay: true'. [default: [treeLeavesDecay: true]]
    S:globalToggles <
        treeLeavesDecay: false
     >

```