# Understanding & Utilising Recurrent Complex:

Recurrent Complex is a versatile mod that can do many things, such as spawn in custom structures, trees, bushes, plants, caves, sky islands, and so on. The customization's made in this tutorial to the world feature Reccomplex heavily; all the custom trees, villages, houses or dungeons you might have already encountered are thanks to this mod. Its creator is Ivorious, so condolences go out to him for his hard work on this mod.

If you want to learn how to use this mod, and to add your own features to minecraft, then read on...
           
___

To start off we will be adding a simple village to the Savanna biome.

The village we will be using has been made by Gazamo; here is the link to the project page: http://www.planetminecraft.com/project/medieval-town-map-pack/

![](http://i.imgur.com/vROpb30.jpg) 

The block selector from reccomplex that is used to select and export a structure operates in a 4-sided manor, because of this in order to export the ring of building on the right which we want as our village, we must create a 4-sided boundary around them. This will be done by removing the land and buildings in a vertical line from the position in the image below.

![](http://i.imgur.com/GTbOCv7.jpg)

Using the block selector tool we'll be right-clicking a block that has been placed below and away from the structure.

![](http://i.imgur.com/qlqWF2a.png)

Next, using the floating block selector tool Ctrl-right-click the air above the structure to the right of where you previously selected, this will create a box.

![](http://i.imgur.com/rZ5CHyW.jpg)

![](http://i.imgur.com/zWSYhBv.jpg)

Press 't' on the keyboard and run the command /#fill minecraft:air; this will replace all the blocks in the selected area with air.

![](http://i.imgur.com/D9ntsKW.jpg)

To keep the immersion I suggest you remove all the spruce trees in the village, this can be done fairly quickly with the help of a tinkers construct lumber axe and a extrautilities2 sickle.

![](http://i.imgur.com/HD77Nis.jpg)

To create an even more realistic effect I have removed all the oak and fir trees, and imported some of the my custom savanna trees.

![](http://i.imgur.com/8fCOAfM.jpg)

To do this, enter the command /#import SavannaTreeV1, it will then ask you to either 'confirm' or 'cancel'; enter /#confirm and the tree will appear like seen below. Use either a destruction builders wand or some other tool to remove all the negative space blocks so that only the tree is left.

![](http://i.imgur.com/yHmR7E8.jpg)

![](http://i.imgur.com/B2NOkDw.jpg)

![](http://i.imgur.com/Km8VxoS.jpg)

Now select the tree by the same method used to select the area before and enter the command /#copy. This will temporarily save the structure and will allow you to paste it anywhere in the world.

Below is an example of me importing my structure through the commands /#paste & /#confirm. Note that any blocks inside the area where the structure will be placed will be removed, so be careful.

![](http://i.imgur.com/SkWvfma.jpg)

![](http://i.imgur.com/wdTaiBc.jpg)

![](http://i.imgur.com/TiDRVAl.jpg)

As you may have noticed, I've also prettied up the place a bit, using bone meal to add more grass and acacia leaves as bushes.

![](http://i.imgur.com/gXFO2H1.jpg)

The final touch-up needed is to replace all the spruce logs with acacia logs. To do this select one corner at the bottom and one corner at the top like before; make sure to get the whole structure in. Then enter the command /#replace minecraft:log2 0 log & property[variant]=spruce.

![](http://i.imgur.com/9iYJvPl.jpg)

![](http://i.imgur.com/URrMIzV.jpg)

![](http://i.imgur.com/3oFDmkO.jpg)

![](http://i.imgur.com/p6FAN0g.jpg)

Although at this point you could progress to the next part, I suggest, since its a village, you add villagers. To do this get a villager spawn egg and some reccomplex barrier blocks. Create a 1x1 square that is 2 blocks high and place the villager in the middle, the barrier blocks will disappear when the structure spawns and are useful to keep the villagers in place to where you want them to be. This same methodology can be applied to any entity that you want in your builds.

![](http://i.imgur.com/DRe410K.jpg)

![](http://i.imgur.com/cPSaNIv.jpg)

![](http://i.imgur.com/A06YgDP.jpg)

At this point we are ready to export the structure. 

If not already selected, re-select the whole structure and enter the command /#replace reccomplex:generic_space 0 air; this will replace all the air blocks in the structure with negative space blocks that will be ignored in generation, thereby allowing other blocks to replace them. This is useful to better immerse the structure into the terrain. 

![](http://i.imgur.com/3oFDmkO.jpg)

![](http://i.imgur.com/h2x0Hbs.jpg)

Now, while still selecting the structure, enter the /#export command. This will bring up a gui as shown below.

![](http://i.imgur.com/CTJ14ay.png)

Firstly, name your structure and set it to 'ACTIVE'; then next tot eh 'Generation' title click 'Edit'. This will bring you to a new screen, click 'Edit' on the line which says 'Natural'. This will again bring you to a new interface. The tab labeled 'Common' determines the structures general frequency, currently is it set to spawn approximately every 100 chunks, for this kind of structure this is an appropriate frequency, so don't chnage it, also do not modify the 'weight' or alter the 'Generation ID'.  

![](http://i.imgur.com/hq8wFlE.png)

![](http://i.imgur.com/cSyxvYQ.png)

![](http://i.imgur.com/6tk8QEA.png)

Now, click on the 'Placer' tab; this will bring you to a new interface, here you need to click on the tab saying 'Customise:Surface'. This will highlight the section below, enabling you to click the 'Edit' tab on the line labelled 'Limit'. This will bring up a new interface that will allow you to modify how the structure is positioned when it spawns.

![](http://i.imgur.com/jJOQy5w.png)

![](http://i.imgur.com/6Rz9qjI.png)

Our structure has its base ground level 5 blocks above the level for which it was selected, to compensate for this we need to raise the structure up 5 blocks when it spawns. To do this click the arrow on the top right until the 'Move' option appears; click this and a new interface will come up. Here you need to set the 'Distance' to -5 which will bring the structure down 5 blocks when it spawns, this offsetting the 5 block distance between the base of the selection and the ground level of the structure.

![](http://i.imgur.com/FXsPJqf.png)

![](http://i.imgur.com/zK6QRYU.png)

Once clicking 'Back' the list will have the top line say 'Move -5'. Click the 'Later' tab to the right of the title to move the line down will it is below the 'Average Surface' line. The logic of this interface is that the 'marker' that determines the spawning position of the structure will move the the world height (Y255), then will find the first surface layer directly downwards, then will move a further 5 blocks down. After this it will either spawn 1 block lower or on the same level due to the 'Mark -1' option.

![](http://i.imgur.com/vSN3Dvg.png)

Next, click 'Back' till you get to the main menu; then click on the 'Biomes' tab. This will bring you to a new interface, click on the 'Customise: Overworld' tab, this will highlight the lines below. On the far right of each line is a ' - ' tab which is red, click this to remove each line till there are none left.

![](http://i.imgur.com/w9M0WVL.png)

![](http://i.imgur.com/tzZdONv.png)

Click the ' + ' tab, this will bring up a new interface. In the box labelled 'Biomes' type 'savanna' and set the 'Weight' to something around 1.5. This will both increase the structures frequency slightly and set it to only spawn in the savanna biome.

![](http://i.imgur.com/oYO66CZ.png)

![](http://i.imgur.com/RDw6gHJ.png)

Once you have done the above you can click 'Back' until you get to the first menu that was opened when we entered the /#export command. 

Down the bottom will be a 'Save' option, click this and the structure will be set to generate in your world, well done!
