This page is under an edit while we upload images. The full guide with images can be found in the following GoogleDoc.
[Creating New Constructable Blocks](https://docs.google.com/document/d/1zQFcIxWZcPSZgc3PzbsXHj373Z_ndUW_Q7HfI3iFV5E/edit?usp=sharing)

# FZM. Eco Mod Tutorial: Creating New Constructable Blocks


### Introduction
I am going to put this up here until the dev's decide to make a better tutorial (probably with cool animated GIF's and things). 

Zeel Nightwolf and I have been making mods for the server we play on and wanted to share some of what we have learned along the way. (FZM = FishZeelMods, original, we know.) You can find me on Discord `FishAus#0367`. You can get in touch with Zeel, `Zeel Nightwolf#7289`.

This tutorial assumes you have either done the tutorial for the ceiling-fan on this wiki, or are better with Unity than I am. 

Also, this is just a basic guide to having something in game work as blocks. If you want to have models that rotate or change mesh based on neighbouring blocks, that is beyond the scope of this tutorial.

**Before we Begin**

Compatible Versions (for this tutorial):
This tutorial has been tested with the below Versions. If you are using a newer or outdated version this tutorial may not work. We will try to update tutorial with the latest versions.

* Eco Version 7.3.1
* EcoModKit version updated for 0.7.3
* Unity Version 2017.3.1f1


**What you Need:**

* Have the above versions of Eco, and Unity Installed with the EcoModKit Setup in your Unity Project.
* To have completed and understood the Ceiling Fan Tutorial.
* An understanding that naming matches between Unity and the C# code is VERY important.  I will highlight where to be careful of naming things when it matters.
* At least one Model that is the size of one in game block. In this tutorial, I make use of the basic cube from the sample object. You can use this too, or import your own model.
* A material for said model.
* A program for writing c# code.

***
### Part 1 - Unity

0. We are going to be using the Voxel Engine Scripts from the Modkit. This tutorial will make use of 
* Block Set Container
* BlockSet
* Custom Builder

![](https://drive.google.com/uc?id=1CBHQM4K9_nQ1OIfVRCeLxEvPb5C8nYwc)
									
1. Right-click in the Hierarchy > select CreateEmpty from the dropdown list. Don't stress over the name, but "Blocks" or “MyBlocks” is ok.

![](https://drive.google.com/uc?id=1sXYjlJWWwkSoC6VdV0hhXaQ3ZrTcM6Yg)

2. Drag in the script for “Block Set Container” found in the EcoModKit > VoxelEnigne to the created object. Alternatively you can add it via the ‘Add Component’ button and searching for Block Set Container.

![](https://drive.google.com/uc?id=1DEb-oJ9WSUq1yVCWPk2i7xgZwzNaFliG)

3. Change the size of the Block Sets to 1.

![](https://drive.google.com/uc?id=15rzspMGjXGXfg9e_4jODaZSGe6uABlPR)

_**A Block Set will group together all the models that are needed to display our new block.**_

4. Create a folder for keeping things organised into your project window. Here I created a folder called `Blocks` under my Mods folder (EcoModMine). This is all just for organisation, it is your preference here what to name your folders.

![](https://drive.google.com/uc?id=1EAIkFVeaYxypzE_YMU7Up9rwExTv2QgH)

5. Right-click on the folder and choose Create. Find VoxelEngine and select “BlockSet”

![](https://drive.google.com/uc?id=1zGUuIo3PeyHPVORurv25D68HP8z3DRJ8)

6. Change the NewBlockSet’s name to something representative of your set.The naming of the BlockSet asset is down to your preference. I have labeled mine “My Beautiful Blocks”. 

7. Right-click on the folder and choose Create. Find VoxelEngine and select “CustomBuilder”

![](https://drive.google.com/uc?id=1utoLmwNnAlSXFY_qYX_IWZ4DJ_CcpniS)
 
8.  Rename the CustomBuilder.asset’s name so you can identify it as a specific type of block. The naming of this is also your preference. I have labelled my CustomBuilder “Beautiful Floor”.

9.  Select your NewBlockSet again in the project window. In the Inspector window, click the New Block button.
Some white text will appear in the space above the buttons and be called “NewBlock”. 
You will need to select this white text by left-clicking on it. 
When there is more than of these created in the window, it can be a little hard to select a specific block so be careful.

### _**NAMING CONSISTENCY WILL BE IMPORTANT HERE!**_

In the info panel below change the name of the of the block. You are going to want to think about what your block will be called in the c# we create later.

For example, in the c# we might define our floor block as

`public partial class BeautifulFloorBlock :
        Block
    { }`

In that case in Unity we will name our new block `BeautifulFloor`

_**Note we don’t include the “Block” part of the class name when naming our object in Unity.**_

![](https://drive.google.com/uc?id=1UCXFaGoI0QoiIdDoFq0p_cRQrXeq1TyA)

10. Now that you have a Name drag the `CustomBuilder` script you created previously into the Builder field. This is the one I named “Beautiful Floor” earlier.

Next add the material for your object to the Material field. 

MinimapColour will determine which colour the block shows on the in game minimap.

Make sure Solid, BuildCollider?, and Rendered are all checked.

Leave the other settings alone. These have uses but not for creating your first block. 

Finally, make sure the shader of the material seen at the bottom is Curved/Standard. 

![](https://drive.google.com/uc?id=1uEG8_oMM0nom-WUktZNo3IiSpb8gwzBw)

11.  Next, select your ‘CustomBuilder’ in the project window and view the “Inspector” window.

![](https://drive.google.com/uc?id=1G1XN616UGK4Xxmj1emB_08uYKdXzHawI)

Change Usage Cases: Size to 1.

Changing the size will create a new dropdown group called Element 0. This will have a number of properties underneath it.

Place the model you are using for your block into the Mesh field. Here it really does want a model despite it being labelled Mesh. 

In this case I am using the model from the SampleObject, which is just a basic cube.
Finally, drag the same material used in the block definition into Preview Material field.


**_Note: Adding an increased size under ‘Usage Cases’ would allow us to add more models and put conditions based on if there are adjacent blocks placed next to it in game. As the purpose of this tutorial is to get a block in game, I have not added that here but in a future update I will (hopefully?) add instructions for doing this._**
**_This would be necessary to have ‘reactive’ blocks that change direction like the Wall, or even to have blocks that change their “appearance” like some floors do._**


![](https://drive.google.com/uc?id=13hrr62MGUuJuet182QDZE2m-S6qhqKK1)

12. Click on the GameObject (MyBlocks) in the Hierachy that we made and renamed at step 1. You can now drag your NewBlockSet asset into the Element 0 field.


_**You can change the Size here and add additional Blocksets to this container. There is no need to have more than one Block Set Container to hold all BlockSets.**_


![](https://drive.google.com/uc?id=1wjes_joe2sn3N5Lk3I9wVxik41ONsnat)

13.   We need to create an Icon for our new block. This is achieved by using the same process to create an Icon for a WorldObject in the ceiling fan tutorial. Put your image for the block in the Foreground and and set a background if desired. 

_**Remember: the colour you set your background to will be the colour of the text that comes up in game for your object.**_

![](https://drive.google.com/uc?id=1TmCCpaq9CJGg8xEGU4UtjuG9zyZcLHc2)

14. So far we have added just one “form” for our new constructable block type.


_**Note: Forms are the available options given to the player when holding shift and scrolling with a hammer equipped and our “Block Type” in the carried slot.**_

![](https://drive.google.com/uc?id=1aQcKUZmzkfeKpIkgW2AkcwbjYLfy1z_N)

If you want to have multiple forms for your block you will need to repeat steps 7 -11 for each form. Each one will need a definition in c#, which we will look at below. Make sure you keep the naming convention discussed in mind.

The simplest to add, as they already have icons in game as shown, are “Floor, Wall, Cube, Roof, Column, Window, Stairs”  Additionally the game also has icons (not shown) for “Fence and Aqueduct”.

***
### Part 2 - C#
To begin with create a .cs file just like you did in the ceiling fan tutorial. Create a new text file and rename it to an appropriate name. E.g. BeautifulBlocks.cs. Open the file in an editor (Notepad++ for example).

Below is an example which places all the required definitions for the BeautifulFloor and BeautifulCube blocks to be placed in the world. I have included recipe and item definitions for completeness. The recipe will require a correct implementation. There is a copyable template below the image as well as some additional notes after the template.

![](https://drive.google.com/uc?id=1yVzhGS6f3p5paiRgqC_8tu8VkbGommC8)

`    namespace Eco.Mods.TechTree`
    `{`
        `using Eco.Gameplay.Components;`
        `using Eco.Gameplay.DynamicValues;`
        `using Eco.Gameplay.Items;`
        `using Eco.Gameplay.Skills;`
        `using Eco.Gameplay.Systems.TextLinks;`
        `using Eco.Shared.Serialization;`
        `using Eco.World;`
        `using Eco.World.Blocks;`

	`//replace this recipe with your own.`
        `public partial class BeautifulBlockRecipe : Recipe`
        `{    `
            `public BeautifulBlockRecipe()`
            `{`
                `this.Products = new CraftingElement[]`
                `{`
                     `new CraftingElement<BeautifulBlockItem>()`
                `};`
                `this.Ingredients = new CraftingElement[]`
                `{`
                    `new CraftingElement<LogItem>(5),`
                    `new CraftingElement<StoneItem>(5),`
                `};`
                `this.CraftMinutes = new ConstantValue(5);`
                `this.Initialize("Beautiful Block", typeof(BeautifulBlockRecipe));`
                `CraftingComponent.AddRecipe(typeof(WorkbenchObject), this);`
            `}`
        `}    `
        `[Serialized]`
        `[Solid, Constructed, Wall]`
        `public partial class BeautifulBlock : Block { }`

        `[Serialized]`
        `[MaxStackSize(20)] // you can change this number to increase the stacksize`
        `[Weight(10000)]`
        `public partial class BeautifulBlockItem : BlockItem<BeautifulBlock>`
        `{`
            `public override string FriendlyName { get { return "Beautiful Blocks"; } }`
            `public override string Description { get { return "Simply Beautiful"; } }`
        `}`
        `//add the below definition with name for each Form of the block you created.`
        `[Serialized]`
        `[Solid, Constructed, Wall]`
        `[IsForm("Floor", typeof(BeautifulBlockItem))]`
        `public partial class BeautifulFloorBlock : Block { }`
        `}`

**Notes about the c#**

On the class definition of the Master Block type
 `      [Serialized]
    	[Solid, Constructed, Wall]
    	public partial class BeautifulBlock : Block { }`
This is to mainly to have something to link the Item Class to.

On the class definition for each form of the block...

The line `[Solid, Constructed, Wall]` are block attributes, there are others but most are not helpful for constructable blocks. One that you might want to add is the `[Watertight]` attribute for the form of “Aqueducts”.

You can add it in the same space as the others to appear as 
`[Solid, Constructed, Wall, Watertight]`.


_**Block Attributes**_

_**Solid**: Has Collision._

_**Wall**: Will be used to create Rooms._

_**Constructed**: The hammer can pick this up._

_**Watertight**: Allows the flow of water if surrounded by this block on the bottom and 2 sides._

The line `[IsForm("Floor", typeof(BeautifulBlockItem))]` is required to define the form of the block. Make sure you put the appropriate form in the quotes. “Floor, Wall, Cube, Roof, Column, Window, Stairs, Fence or Aqueduct”. See Step 14 in the Unity section for a description of Forms.

Finally, make sure your class name of each form matches the name you gave the Block inside the NewBlockSet script in Unity. So

`public partial class BeautifulFloorBlock : Block { }`

Matches with “BeautifulFloor” named block inside the BlockSet in Unity.

***
### Part 3 - Server Test

Export your bundle from Unity to the Mods directory of your Eco Server, just like you did in the ceiling fan tutorial. Make sure you place your new C# script in the Mods folder also.

Boot up the server and a client and get into game.

Once inside the game you can type in the chat box
“/give YourNamedBlock”  (eg. /give BeautifulBlock)

Your block should appear in the carried section with it’s icon.

![](https://drive.google.com/uc?id=1aQcKUZmzkfeKpIkgW2AkcwbjYLfy1z_N)

Equip the hammer. Hit Tab and left click on the picture of the default block form that is showing with the word “Shift” overlayed. Check each of the forms you created in your c# file is present.

You will not see a ghost model appear for placing your new block but the hammer will give the interaction “Place” on screen.

![](https://drive.google.com/uc?id=18M-ixEmhyMq9C01XXgeJp9Lmj9NDxgLm)

Right click to place your block. The model and material of your block should appear in game.

![](https://drive.google.com/uc?id=1N200GIUsyYJuqNTNtF71Uts0gqa0Y8OS)

_End of Tutorial._ 

**Acknowledgements:**

Thanks to the following people in assisting getting this tutorial out in any of it’s revisions…

* **ZeelNightwolf**, for providing editing, information, models for testing and general moral support :)

* **Psycho Romeo**, for providing awesome feedback on improving the simplicity, layout and language used throughout the tutorial. Also for proofreading my terrible grammar.

* **Strange Loop Games**, for providing the game, and the EcoModKit.


