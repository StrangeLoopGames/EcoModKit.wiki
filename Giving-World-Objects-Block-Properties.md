The guide can also be found in the following GoogleDoc.
[Making World Objects Have Block Properties](https://drive.google.com/open?id=1FxcMso4O4ZQ0gQEzO8ToJ84zN_PcuANkWan5UFm20oE)

# FZM. Eco Mod Tutorial: Making World Objects Have Block Properties


### Introduction

Zeel Nightwolf and I have been making mods for the server we play on and wanted to share some of what we have learned along the way. (FZM = FishZeelMods, original, we know.) You can find me on Discord FishAus#0367. You can get in touch with Zeel, Zeel Nightwolf#7289.

This tutorial assumes you have either done the tutorial some previous tutorials.
* [Ceiling-Fan tutorial: SeanAtr (SLG)](https://github.com/StrangeLoopGames/EcoModKit/wiki/Tutorial-Ceiling-Fan-Light)
* [Creating new constructable blocks: FZM tutorial.](https://github.com/StrangeLoopGames/EcoModKit/wiki/Creating-New-Constructable-Blocks)

**Before we Begin**

Compatible Versions (for this tutorial):
This tutorial has been tested with the below Versions. If you are using a newer or outdated version this tutorial may not work. We will try to update tutorial with the latest versions.

* Eco Version 7.4
* EcoModKit version updated for 0.7.3
* Unity Version 2017.3.1f1


**What you Need:**

* Have the above versions of Eco, and Unity Installed with the [EcoModKit](https://github.com/StrangeLoopGames/EcoModKit/wiki/Installation) Setup in your Unity Project.
* To have completed and understood the [FZM Eco Mod Tutorial: Creating New Constructable Blocks](https://github.com/StrangeLoopGames/EcoModKit/wiki/Creating-New-Constructable-Blocks)
* The world object model (Archway) and the materials from our [download](https://drive.google.com/uc?id=11XtifQ-hBygaOxBTHJD1hdgATg20bx19).


### Background
It is important for us to make a distinction between “World Objects” (Crafting tables, room decorations etc.) and ”Blocks” (walls, floors, terrain etc.) When we are creating the things which will go in the world.

**World Objects:**

* Have Collision (will stop you walking through them)
* Are often 1 block in size or larger.
* Typically interactable through a GUI
* Have a range of components such as Authorisation or Crafting that might be added to them.

**Blocks:**

* Have Collision (will stop you walking through them) with the exception of Water which has no collision.
* Are typically only 1 block in size.
* Are interactable via a tool with no GUI
* Have a range of attributes that describe how other things behave around them. (Solid, Watertight, Wall etc..)

This is a really useful separation for function. However, there might be the case where we need a World Object to act have some Block attributes. The game already provides us with an example of this, ramps. Ramps are World Objects with interactivity turned off and that have Block attributes.

Creating different sized ramps might be useful for design aesthetics so it would be helpful to know how to set it all up. What is more interesting (IMHO) is the creation of large objects that might act as walls for your house, like the Rolling Stone Door in [FZM_Tools Mod](https://fzmods2018.wixsite.com/fzmods/ecomods).

This tutorial will go through how to make a Large Archway 3 X 3 , which will provide entry to and from a house and the room will not break behind it.
Clearly this is for tutorial purposes as it is not intended that rooms have gaps that are not doors bigger than 1X2.

A 3 X 3 World Object stuck in a wall would normally break a room as the room would see a gap of 3 X 3. Try sticking a Carpentry table in a wall gap to see that World Objects can’t be used to make walls.

We will go through 3 steps:
* Making the World Object in Unity
* Creating the .cs to link it all.
* Making the required BlockSets

***
### Part 1 - Making the World Object
1. For this tutorial we are providing a model and material to help you follow through the steps, feel free to use your own models and materials. 

[Download Model and Material](https://drive.google.com/uc?id=11XtifQ-hBygaOxBTHJD1hdgATg20bx19)

2.  The model and material are in a unity package.
Open your project in Unity and got the menu Assets > Import Package > Custom Package.
Navigate to the unity package on your computer and import it into Unity.

3. Set up the Archway model in your scene’s Hierarchy. Follow the guide on the ceiling fan to get your object set up correctly. 

_**Note: The following steps are to change how the player collides with the object. Normally, you will use a box collider and the player will collide with it. Though, for our Archway we want to walk through it therefore we will set the player to collide with the Mesh instead.**_

4. Select your object, right click the Box Collider Component and remove component.

![](https://drive.google.com/uc?id=1TmOucUjEJAwPMKglDrLtPD48XaRx3g3k)

Now, click Add Component and add a Mesh Collider. 

![](https://drive.google.com/uc?id=1hhWnox-3aJNjq9vPD1OtHqkzNwQb6MZa)

_**Note: If the object you are trying to make here is something that needs to have vehicles run on it you should set the layer of the toplevel node for the object as Terrain. (Found in the top right of the inspector next to Tag.)**_

![](https://drive.google.com/uc?id=1pPz1Vyt8z3M7LiTi8oat7PH2Y1kiKov1)

***

### Part 2 - Creating the C#

5. We will be having the (invisible and non-collidable) occupancy blocks of the Archway have the block properties we desire. 

There are already some occupancy blocks defined. The list of these with the properties attached are: 

* SolidWorldObjectBlock - Solid 
	//Stop water flow

* BuildingWorldObjectBlock - Solid, Wall
	//Stop water flow and act as a wall for rooms

* FertileWorldObjectBlock - Solid, Fertile, Tilled
	//Stop water flow and allow object to grow plant in block above it.

* PipeSlotBlock - Solid
	//Stop water flow & provide connection point for pipe.

* StoneRoadWorldObjectBlock -Solid, Wall, Road
	//Stop water flow, act as wall for rooms, have a cartspeed. (useful for ramps)
	// also DirtRoadWorldObjectBlock and AsphaltRoadWorldObjectBlock

For what we want we can certainly use the ‘BuildingWorldObjectBlock’ occupancy and ignore this blockset creation. However, if you wanted a different combination of block properties than what these provide we will need to create our own. (see Part 3)

6. Create the c# code for the Archway object like you would for any block. (Item ,Object, Recipe)

You should also include the following method in the Object code to stop the Object being interacted with.
```
public override InteractResult OnActInteract(InteractionContext context) => InteractResult.NoOp;
```


7. What we need to do is designate the BuildingWorldObjectBlock as the type of occupancy we want this object to have. To do that we need to have a static constructor for the object in the object class. It should look like this. 

```
    [Serialized]
    public partial class ArchwayObject : WorldObject
    {
        public override string FriendlyName { get { return "Archway"; } }
  
        static ArchwayObject()
        {
            WorldObject.AddOccupancy<ArchwayObject>(new List<BlockOccupancy>(){
                new BlockOccupancy(new Vector3i(0, 0, 0), typeof(BuildingWorldObjectBlock)),
                new BlockOccupancy(new Vector3i(0, 1, 0), typeof(BuildingWorldObjectBlock)),
                new BlockOccupancy(new Vector3i(0, 2, 0), typeof(BuildingWorldObjectBlock)),
	    new BlockOccupancy(new Vector3i(-1, 0, 0), typeof(BuildingWorldObjectBlock)),
                new BlockOccupancy(new Vector3i(-1, 1, 0), typeof(BuildingWorldObjectBlock)),
                new BlockOccupancy(new Vector3i(-1, 2, 0), typeof(BuildingWorldObjectBlock)),
	    new BlockOccupancy(new Vector3i(-2, 0, 0), typeof(BuildingWorldObjectBlock)),
                new BlockOccupancy(new Vector3i(-2, 1, 0), typeof(BuildingWorldObjectBlock)),
                new BlockOccupancy(new Vector3i(-2, 2, 0), typeof(BuildingWorldObjectBlock)),
                });
        }
    }

```

The 3 numbers in the Vector3i represent the x,y,z offsets of your Unity object.
0,0,0 is the block that is”placed” in world. X & Z are the horizontal plane and Y is the vertical plane.

BlockOccupancy is how the game checks if an nothing is in the way of placing your object. All objects and blocks in the game have an occupancy.


If you want to create your own occupancy definition with different properties you would replace the ‘BuildingWorldObjectBlock’ in the above code with your defined block. You will need to define your block in a c# file too.

Move onto Part 4 if you are not creating your own BlockSet.

***

### Part 3 - Setting up the Blocksets in Unity &C#
(if you want different properties.)

8. If you have not already got one create a new BlockSetContainer. [See Here](https://github.com/StrangeLoopGames/EcoModKit/wiki/Creating-New-Constructable-Blocks#part-1---unity).

Make sure there is a free space for your new BlockSet to go in.

9. Create a new BlockSet as per the linked tutorial. Create a new Block inside it.
Give it a name (e.g. MyTypeofWorldObject ) make sure you know exactly what you type here for the c#..

10. Set the following properties on your new block.

* Name - MyTypeofWorldObject
* Layer - Terrain
* Category - Building
* Builder - None
* Material - None
* Solid - Unchecked
* BuildCollider - Unchecked
* Rendered - Unchecked
* Water - Unchecked
* Empty - Unchecked

Everything else leave as default.

11. Create a c# file and add a class (you can of course just add this class to the c# file you created for the Archway.)

```
     [Serialized, Transient, BlockAttribute, BlockAttribute]
    public class MyTypeofWorldObjectBlock : WorldObjectBlock
    {
        public MyTypeofWorldObjectBlock(WorldObject obj) : base(obj)
        { }

        protected MyTypeofWorldObjectBlock()
        { }
    }

```

Replace BlockAttribute with your desired attributes such a Solid, Wall, etc. (Leave Transient as it is used by the game code to make checks)

Replace MyTypeofWorldObject  with the name you used in your BlockSet in Unity make sure you keep Block at the end in the c# and that your Unity name does not have Block at the end.

You will also need to add 

```
using Eco.World.Blocks;
```

As at the top of the c# with the other references.


### Part 4 - Server Test

Export your bundle from Unity to the Mods directory of your Eco Server, just like you did in the ceiling fan tutorial. Make sure you place your new C# script in the Mods folder also.

Boot up the server and a client and get into game.

Once inside the game you can type in the chat box
“/give Archway”  

The Archway should appear in your inventory along with its icon (if you gave it one).
Place it and then build a room using using the Archway as part of the wall. 
Once the room has no other gaps that would normally break the wall you should get room information appear.

![](https://drive.google.com/uc?id=13JAg23wDEirllos2yQgmUuWluc_w3gUh)

![](https://drive.google.com/uc?id=1ap6dOY_GMPGz4hy9clL9pND-O1KIcErA)

_End of Tutorial._ 

 **Acknowledgements:**

Thanks to the following people in assisting getting this tutorial out in any of it’s revisions…

* **ZeelNightwolf**, for providing editing, information, models for testing and general moral support :)

* **Strange Loop Games**, for providing the game, and the EcoModKit.

