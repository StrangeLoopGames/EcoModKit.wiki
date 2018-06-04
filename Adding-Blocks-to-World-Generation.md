The guide can also be found in the following GoogleDoc.
[Adding Blocks to World Generation](https://docs.google.com/document/d/1vX14udkjvnPiWgI8HzTu4QvmNqtQxXPLoG0KBh7_cEo/edit?usp=sharing)

# FZM. Eco Mod Tutorial: Adding Blocks to World Generation


### Introduction
I am going to put this up here until the dev's decide to make a better tutorial (probably with cool animated GIF's and things). 

Zeel Nightwolf and I have been making mods for the server we play on and wanted to share some of what we have learned along the way. (FZM = FishZeelMods, original, we know.) You can find me on Discord `FishAus#0367`. You can get in touch with Zeel, `Zeel Nightwolf#7289`.


**Before we Begin**

Compatible Versions (for this tutorial):

This tutorial has been tested with the below Versions. If you are using a newer or outdated version this tutorial may not work. We will try to update the tutorial with the latest versions.

* Eco Version 7.4.6

What You Need:

* Have the above versions of Eco
* The exact reference to the block (see part one) that you wish to add to the world generation.
* A simple text editor: I would recommend something that has a bit more features than just Notepad. Something like NotePad++.
* To have some knowledge of JSON structure requirements. You will be editing the World Generator Config file which is in JSON.


```
Editing JSON is easy to get wrong. 
Please make a copy of your original files before making edits.
```

***
### Part 1 - Finding the block reference.
We are going to be adding the Hewn Log Floor Block to world generation in this tutorial. You can use any block you like, including ones you make yourself you will just need to make sure you get the correct reference for the block you want to use.

Navigate to your server folder.
(likely C:\Program Files (x86)\Steam\steamapps\common\Eco Server\ )

From the Eco Server folder navigate to \Mods\AutoGen\Forms and open the file titled HewnLog.cs in a text editor such as NotePad++ and you will see the following from the top of the file:

```
namespace **Eco.Mods.TechTree**
{
    using System;
    using System.Collections.Generic;
    using System.ComponentModel;
    using Eco.Gameplay.Blocks;
    using Eco.Gameplay.Components;
    using Eco.Gameplay.DynamicValues;
    using Eco.Gameplay.Items;
    using Eco.Gameplay.Objects;
    using Eco.Gameplay.Players;
    using Eco.Gameplay.Skills;
    using Eco.Gameplay.Systems.TextLinks;
    using Eco.Shared.Serialization;
    using Eco.Shared.Utils;
    using Eco.World;
    using Eco.World.Blocks;
    using Eco.Gameplay.Pipes;
    
    [Serialized]
    [Wall, Constructed, Solid, BuildRoomMaterialOption]
    [Tier(1)]
    [IsForm("Floor", typeof(HewnLogItem))]
    public partial class _HewnLogFloorBlock_ :
        Block
    { }
```

This is the **namespace** that the classes defined below are going to be contained in “**Eco.Mods.TechTree**” followed by the references to other namespaces that are required to compile these classes in the program. “ using …..”
After this, the class definition, with the _class name HewnLogFloorBlock_ followed by the definition of the other classes of HewnLogXXXBlock, but we only want the floor block right now.

We are interested in the namespace and class name. 
Putting them together the complete reference is “**Eco.Mods.TechTree**._HewnLogFloorBlock_”.

***
### Part 2 - Changing the World Generator config.
Open the WorldGenerator.Eco config file from your server in Notepad++

If you are using a server that is pre-7.4.6 this is slightly more difficult as each entry in the config contains an id. _E.g "$id": "8"._
This means anything you add needs to not have an existing ID already in the file. From 7.4.6 the ID has been removed which simplifies creating the new entries in the file. This is the version I will be working with.
World Generation settings are controlled by Stacked “Modules”, The top level being “World”.

On line 58 of the file you will see the following:

```
"TerrainModule": {
    "Name": "World",
    "Modules": [
```

This essentially starts the reading of the “modules” that will be used to generate the world.
Directly after you will see the first “module” defined:

```

{
        "$type": "Eco.WorldGenerator.SimpleTerrainModule, Eco.WorldGenerator",
        "HeightRange": {
          "min": -0.05,
          "max": 0.0
        },
        "DepthRange": {
          "min": 0.0,
          "max": 0.0
        },
        "Default": {
          "Type": "Eco.World.Blocks.SandBlock, Eco.World"
        },
        "Name": "Shoreline",
        "Modules": []
      },
```
This is the simplest implementation of a module.

It is also a really good one to examine to understand what Height and Depth are doing in a module because we know how the sand on the shore works (single layer of sand at one level) so it’s easy to compare changes, and the Height and Depth are essentially 0 for both Min and Max settings.

We will test some extreme changes to get a sense of what is going on.
Change the _"HeightRange": {_
          _"min": -1.0,_
          _"max": 1.0_
**_Height Range must be between -1.0 and 1.0._**

Generate a new world (make sure you delete the files in the storage folder). Sand covers every surface from the highest mountain to the bottom of the sea. The sand is still a single layer deep though. Height apparently defines the y-values that the module will be applied, this is as a percentage of max map height. 0.0 is our sea level.

Reset Height back to the original settings.
Change the _"DepthRange": {_
          _"min": 0.0,_
          _"max": 1.0_
**_Depth Range must be between 0.0 and 1.0._**

Generate a new world. Sand is now only at the shore line level but digging it reveals that there is sand now 3 layers deep. Indicating depth may play a role in how far beneath the place “TopBlock” the blocks will go.
We can test things a bit further by removing all modules except “shoreline” (I will post a fully working config at the end of the tutorial with only the shoreline module)

Finally, Change the_ "HeightRange": {_
          _"min": -1.0,_
          _"max": 1.0_
Change the _"DepthRange": {_
          _"min": 0.0,_
          _"max": 0.1_

This allows sand blocks to be at every level height but digging down into the sand you will hit bedrock about 5 or 6 blocks down. This appears to confirm how Height and Depth are working.

Note: Bedrock appears to be placed by default by the seed and then the modules will override those blocks.

Reset settings back to the original settings.
The block that will be placed in the module is defined in the default type this is sand.
_ "Default": {_
          _"Type": "Eco.World.Blocks.SandBlock, Eco.World"_

Finally, we have a name for the module (which is just a string for identification purposes) and a definition of an array of modules.      
_ "Modules": []_
There are no nested modules for the shoreline. 
If we really wanted to we could nest a module inside this array and declare another type of block that would be generated on the shoreline. It would take the place of any sand block and would need to be created using a “StandardTerrainModule” not a “SimpleTerrainModule” to generate some groupings of the block. However, we are going to move onto looking at the next set of code to understand this a bit more.

I have broken up the next bit of code into 3 sections each representing a nested layer of a module.

The next module set is for the generation of the surface blocks. The first/top level module looks similar to the “shoreline” module above, this one spanning the entire height of the map and filling with Dirt Blocks 

```
{
        "$type": "Eco.WorldGenerator.SimpleTerrainModule, Eco.WorldGenerator",
        "HeightRange": {
          "min": -1.0,
          "max": 1.0
        },
        "DepthRange": {
          "min": 0.0,
          "max": 0.1
        },
        "Default": {
          "Type": "Eco.World.Blocks.DirtBlock, Eco.World"
        },
        "Name": "Surface",
        "Modules": [       
```

Since we know what height and depth are doing we can move to the first sub-module. (you will notice the “Modules” array gets opened and then the next module starts).
The first nested module is a bit more complex and uses the StandardTerrainModule.

```

{
            "$type": "Eco.WorldGenerator.StandardTerrainModule, Eco.WorldGenerator",
            "NoiseRange": {
              "min": 0.6,
              "max": 1.0
            },
            "NoiseFrequency": 40.0,
            "NoiseSeed": 477653963,
            "HeightRange": {
              "min": -1.0,
              "max": 1.0
            },
            "DepthRange": {
              "min": 0.0,
              "max": 1.0
            },
            "Default": {
              "Type": "Eco.Mods.TechTree.StoneBlock, Eco.Mods"
            },
            "Modules": [
```
In addition to Height and Depth, we now have a “NoiseRange” and “NoiseFrequency” setting.
Noise is a method of blending materials to create textures. If you are interested here are some references:

[https://en.wikipedia.org/wiki/Perlin_noise ](https://en.wikipedia.org/wiki/Perlin_noise )
[http://flafla2.github.io/2014/08/09/perlinnoise.html](http://flafla2.github.io/2014/08/09/perlinnoise.html)

The math is beyond the scope of this tutorial and there are other parts of the world generation that affect what you will actually observe in your final generated world but to get an idea you can think of noise as a box which contains a needle on a scale sitting at 0. 
The bottom of the scale is at -1.0 and the top of the scale is 1.0. The needle has a bias for resting at 0 so it is more likely the needle will rest around there and less likely to be at the extremities. Each time you hit the box the needle shakes and moves position. 

You set a “NoiseRange” which when checked will determine if the block is changed from a parent module block (dirt) to a sub-module block (stone).

You set a “NoiseFrequency” which determines how often you hit the box to change the position of the needle.  This leaves you with 4 scenarios which can be tested (configs at end of tutorial)

![](https://drive.google.com/uc?id=1cl8WbBIBv5r6Mlbc6MuY3FpAcue-BTxx)

So if you want more ore to generate in your world in larger veins, move the “NoiseRange” so that it includes numbers closer to 0 AND lower the “NoiseFrequency” for that ores sub-module.

The next bit of code is a sub-module of the Stone sub-module we just examined.

```
{
                "$type": "Eco.WorldGenerator.StandardTerrainModule, Eco.WorldGenerator",
                "NoiseRange": {
                  "min": 0.4,
                  "max": 1.0
                },
                "NoiseFrequency": 25.0,
                "NoiseSeed": 207222451,
                "HeightRange": {
                  "min": -1.0,
                  "max": 1.0
                },
                "DepthRange": {
                  "min": 0.0,
                  "max": 1.0
                },
                "Default": {
                  "Type": "Eco.Mods.TechTree.CoalBlock, Eco.Mods"
                },
                "Modules": []
              },
```

This generates coal by replacing stone blocks that have just been created, it can only create coal where stone replaced dirt in the previous module. So you can see that each sub-module relies on what happens above it.

After coal we have IronOre, CopperOre and GoldOre, all of which are sub-modules of stone so will replace more stone and not each other.

The next bit of code we have defines the “Underground”. It is only the underground though by virtue of the depth range. “Surface” was 0.0 to 0.1 deep, ”Underground” is 0.1 to 0.8 deep (below this we would get bedrock as nothing is defined for that depth).

We could change the depth of “Underground” to be 0.1 to 0.5 and add an entirely new layer made up of just Coal and set it’s depth to be 0.5 to 0.8. It would just take correctly putting it into the JSON.

In any case here is the code:

```
{
        "$type": "Eco.WorldGenerator.SimpleTerrainModule, Eco.WorldGenerator",
        "HeightRange": {
          "min": -1.0,
          "max": 1.0
        },
        "DepthRange": {
          "min": 0.1,
          "max": 0.8
        },
        "Default": {
          "Type": "Eco.Mods.TechTree.StoneBlock, Eco.Mods"
        },
        "Name": "Underground",
        "Modules": [
```
No dirt this time our SimpleTerrainModule for the “underground” uses stone as the parent block, everything else will replace the stone. Below this code is the sub-modules which work the same way as the sub-modules for the surface did using noise to replace blocks.

***
### Part 3 - Adding a New block to be generated.
Now that we have an idea about what is really going on, we can finally get to adding our bock.

We need 3 things;
What block are we adding: Eco.Mods.TechTree.HewnLogFloorBlock
Where are we putting it: On the surface replacing dirt.
How often: Not often, but when it does it should be in largish chunks.

Here is the code you can use for this to happen:

```
{
            "$type": "Eco.WorldGenerator.StandardTerrainModule, Eco.WorldGenerator",
            "NoiseRange": {
              "min": 0.7,
              "max": 1.0
            },
            "NoiseFrequency": 20.0,
            "NoiseSeed": 1597271215,
            "HeightRange": {
              "min": -1.0,
              "max": 1.0
            },
            "DepthRange": {
              "min": 0.0,
              "max": 1.0
            },
            "Default": {
              "Type": "Eco.Mods.TechTree.HewnLogFloorBlock, Eco.Mods"
            },
            "Modules": []
          },
```
You will need to place this carefully… Here is a screenshot showing where in the file I placed it assuming you have the base worldgenerator.eco file.

![](https://drive.google.com/uc?id=1FEehjlBA1xYkZaHaC9MvPuzPwg0txIk6)

And here is some Hewn Log that was spawned on the surface of our new world…

![](https://drive.google.com/uc?id=1Ya5kiGPjRkCMWnep64ofq3i3jSo2Qj1N)

If something went wrong with inserting the JSON the compiler may have put some information in a dump file for you to diagnose what the issue was. 

Viper has an excellent tool for editing Eco config files. [https://eco.viper.wtf/](https://eco.viper.wtf/)
This tool is simply amazing and if you don’t have it already you really should, we have discussed the potential for his tool to include world generation editing as well and he will be working on it, so in the future there should be better options for changing the config without directly editing the JSON.

Now go forth and replace that HewnLog with a more useful blocks of your own design like Clay or Uranium.

Note: due to the settings some of these world generations will stall when attempting to generate special features (stupid dolphin) if it does just retry I found about 3 in 5 attempts to generate worked.

Downloadable WorldGenerator Files:
Frequent Small Patches of Stone [https://drive.google.com/open?id=1_FPj8zwmicQgf8ryz5a-SeKIuaixrO0q](https://drive.google.com/open?id=1_FPj8zwmicQgf8ryz5a-SeKIuaixrO0q)

Frequent Large Patches of Stone
[https://drive.google.com/open?id=1vs9S7qrwACuxZRFMDZZIq4V7HdRJ5k9d](https://drive.google.com/open?id=1vs9S7qrwACuxZRFMDZZIq4V7HdRJ5k9d)

Infrequent Small Patches of Stone
[https://drive.google.com/open?id=1NYucKli05T5HfmdFYDFD-fFancnw0pNW](https://drive.google.com/open?id=1NYucKli05T5HfmdFYDFD-fFancnw0pNW)

Infrequent Large Patches of Stone
[https://drive.google.com/open?id=1rLFBfCw5mIjHRULbv12rxX1knSOKfRcS](https://drive.google.com/open?id=1rLFBfCw5mIjHRULbv12rxX1knSOKfRcS)

Shoreline only with bedrock elsewhere.
[https://drive.google.com/open?id=1QONI4nqE7URQjGUtmXv7FF6ALkgFUowT](https://drive.google.com/open?id=1QONI4nqE7URQjGUtmXv7FF6ALkgFUowT)


Want to know how to make blocks? Check out some of our other block tutorials here:
[https://github.com/StrangeLoopGames/EcoModKit/wiki/Creating-New-Constructable-Blocks](https://github.com/StrangeLoopGames/EcoModKit/wiki/Creating-New-Constructable-Blocks)
[https://github.com/StrangeLoopGames/EcoModKit/wiki/Utilizing-The-Custom-Builder](https://github.com/StrangeLoopGames/EcoModKit/wiki/Utilizing-The-Custom-Builder)

_End of Tutorial._ 


**Acknowledgements:**

Thanks to the following people in assisting getting this tutorial out in any of it’s revisions…

* **ZeelNightwolf,** for providing editing, information, and general moral support :)

* **Psycho Romeo,** for providing awesome feedback on improving the simplicity, layout and language used throughout the tutorial. 

* **Viper,** for making a great tool, and for assisting in editing and proofing the tutorial.

* **Strange Loop Games,** for providing the game.


