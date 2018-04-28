
# FZM. Eco Mod Tutorial: Creating Professions, Specializations and Skills

## Introduction

Zeel Nightwolf and I have been making mods for the server we play on and wanted to share some of what we have learned along the way. (FZM = FishZeelMods, original, we know.) You can find me on Discord `FishAus#0367`. You can get in touch with Zeel, `Zeel Nightwolf#7289`.

This tutorial assumes you have either done the tutorial for the ceiling-fan.
This tutorial is c# (and therefore text) heavy. Sorry about the lack of pictures to break it up.

**Before we Begin**
Compatible Versions (for this tutorial):
This tutorial has been tested with the below Versions. If you are using a newer or outdated version this tutorial may not work. We will try to update tutorial with the latest versions.

* Eco Version 7.3.1
* EcoModKit version updated for 0.7.3
* Unity Version 2017.3.1f1

**What You Need:**

* Have the above versions of Eco
* A preferred code editor (notepad++, visual studio etc.)
* To have completed and understood the ceiling-fan tutorial on the eco modkit wiki.


## Part 1 - Creating a ‘Profession’ in C#

Create a new .cs file in your preferred editor.

You will need the following declare the following ‘using directives’ for this tutorial in your c# file.

```
using System;
using Eco.Core.Plugins.Interfaces;
using Eco.Core.Utils;
using Eco.Gameplay.Components;
using Eco.Gameplay.DynamicValues;
using Eco.Gameplay.Items;
using Eco.Gameplay.Players;
using Eco.Gameplay.Skills;
using Eco.Gameplay.Systems.TextLinks;
using Eco.Gameplay.Systems.Tooltip;
using Eco.Mods.TechTree;
using Eco.Shared.Localization;
using Eco.Shared.Serialization;
```

This tutorial will create an Artist Profession and a Painting Specialization underneath it.
Replace our Artist specific names and calls with your own profession you wish to create.


First we create our ‘Profession’ Skill.
Since the ‘Profession’ does not get unlocked through SkillPoints most of the is just required to satisfy the requirement for a skill class.

Important here is your _“Friendly Name”_ everything else can be set to the same as shown.

```
[Serialized]
public partial class ArtistSkill : Skill
{
        public override string FriendlyName { get { return "Artist"; } }
        public override string Description { get { return Localizer.Do(""); } }

        public static int[] SkillPointCost = { 1, 1, 1, 1, 1 };
        public override int RequiredPoint { get { return this.Level < this.MaxLevel ? SkillPointCost[this.Level] : 0; } }
        public override int PrevRequiredPoint { get { return this.Level - 1 >= 0 && this.Level - 1 < this.MaxLevel ? SkillPointCost[this.Level - 1] : 0; } }
        public override int MaxLevel { get { return 1; } }
}
```

## Part 2 - Ensuring the ‘Profession’ is assigned to each user.

Next we create the a plugin to run when a user logs into our world.
This ensures our 'Profession' is correctly given out to each user and they can access it.
If you want to create multiple professions you can add them inside the `OnUserLoggedIn` event in this plugin.

```
public class ApplyNewRootSkills : IModKitPlugin, IInitializablePlugin
    {
        public string GetStatus()
        {
            return String.Empty;
        }

        public void Initialize(TimedTask timer)
        {
            UserManager.OnUserLoggedIn.Add(u => {
                if (!u.Skillset.HasSkill(typeof(ArtistSkill)))
                    u.Skillset.LearnSkill(typeof(ArtistSkill));
            });
        } 
    }
```

## Part 3 - Creating a ‘Specialization’ in C#

Next  create the ‘Specialization’ for the profession.
Here again most of the code should stay the same except _“Friendly Name”_
Super important is to make sure the `[RequiresSkill(typeof(ArtistSkill), 0)]` line references the class name for the ‘Profession’ created in Part 1.

```
    [Serialized]
    [RequiresSkill(typeof(ArtistSkill), 0)]
    public partial class PaintingSkill : Skill
    {
        public override string FriendlyName { get { return "Painting"; } }
        public override string Description { get { return Localizer.Do(""); } }

        public static int[] SkillPointCost = { 1, 1, 1, 1, 1 };
        public override int RequiredPoint { get { return this.Level < this.MaxLevel ? SkillPointCost[this.Level] : 0; } }
        public override int PrevRequiredPoint { get { return this.Level - 1 >= 0 && this.Level - 1 < this.MaxLevel ? SkillPointCost[this.Level - 1] : 0; } }
        public override int MaxLevel { get { return 1; } }
    }
```

## Part 4 - Creating access to the ‘Specialization’ through a skill book & scroll.

Next we create the definitions for the SkillBook and SkillScroll required to learn the ‘Specialization’

```  
    [Serialized]
    public partial class PaintingSkillBook : SkillBook<PaintingSkill, PaintingSkillScroll>
    {
        public override string FriendlyName { get { return "Painting Skill Book"; } }
    }
```
``` 
    [Serialized]
    public partial class PaintingSkillScroll : SkillScroll<PaintingSkill, PaintingSkillBook>
    {
        public override string FriendlyName { get { return "Painting Skill Scroll"; } }
    }
```


Also we want to create a recipe for our SkillBook and attach it to the research table.
The line [RequiresSkill(typeof(TailoringSkill), 0)] will set the prior ‘Specializations’ to be researched before being able to research this one.

```
    [RequiresSkill(typeof(TailoringSkill), 0)]
    public partial class PaintingSkillBookRecipe : Recipe
    {
        public PaintingSkillBookRecipe()
        {
            this.Products = new CraftingElement[]
            {
                new CraftingElement<PaintingSkillBook>(),
            };
            this.Ingredients = new CraftingElement[]
            {
                new CraftingElement<BoardItem>(typeof(ResearchEfficiencySkill), 20, ResearchEfficiencySkill.MultiplicativeStrategy),
                new CraftingElement<PaperItem>(typeof(ResearchEfficiencySkill), 40, ResearchEfficiencySkill.MultiplicativeStrategy),
                new CraftingElement<ClothItem>(typeof(ResearchEfficiencySkill), 10, ResearchEfficiencySkill.MultiplicativeStrategy),
            };
            this.CraftMinutes = new ConstantValue(30);

            this.Initialize("Painting Skill Book", typeof(PaintingSkillBookRecipe));
            CraftingComponent.AddRecipe(typeof(ResearchTableObject), this);
        }
    }
```

## Part 5 - Creating ‘Skill’ lines for a ‘Specialization’

Skill lines in the game typically determine what a player in this ‘Specialization’ has access to/ can create each level and the subskills which handle efficiency and speed of creation.

To add a top level skill line make sure the line [RequiresSkill(typeof(PaintingSkill), 1)] is included above the class for your new skill line and references the ‘Specialization Skill’ type.
The skill line produced below demonstrates a top level skill.
Important fields are _“Friendly Name”_, _"SkillPointCost"_ and _"MaxLevel"_.
These should be set to values that make sense for your new skill.
 
The _SkillPointCost_ list will define what a new level in this line will cost in SkillPoints.
 
_MaxLevel_ will determine how many levels are possible.

```
    [Serialized]
    [RequiresSkill(typeof(PaintingSkill), 1)]
    public partial class CanvasPaintingSkill : Skill
    {
        public override string FriendlyName { get { return "Canvas Painting"; } }
        public override string Description { get { return Localizer.Do(""); } }

        public static ModificationStrategy MultiplicativeStrategy =
            new MultiplicativeStrategy(new float[] { 1, 1 - 0.2f, 1 - 0.35f, 1 - 0.5f, 1 - 0.65f, 1 - 0.8f });
        public static ModificationStrategy AdditiveStrategy =
            new AdditiveStrategy(new float[] { 0, 0.2f, 0.35f, 0.5f, 0.65f, 0.8f });
        public static int[] SkillPointCost = { 1, 2, 2, 3, 3 };
        public override int RequiredPoint { get { return this.Level < this.MaxLevel ? SkillPointCost[this.Level] : 0; } }
        public override int PrevRequiredPoint { get { return this.Level - 1 >= 0 && this.Level - 1 < this.MaxLevel ? SkillPointCost[this.Level - 1] : 0; } }
        public override int MaxLevel { get { return 4; } }
}
```


Next we have our subskills for efficiency and speed. Make sure you lay out how you want the subskills to work. In this example the efficiency skill requires the top level skill and the speed skill requires the efficiency skill so will be chained below each other in the skills list. (see the requires skill lines for each code set)

Now the _"ModificationStrategies"_ are important these determine the bonus efficiency or speed applied when using these skills in recipes. I recommend not changing them, these are the defaults on all the vanilla skills.

Adjust the _SkillPointCosts_ for what you want each level in the skill to be worth though.


```    
    [Serialized]
    [RequiresSkill(typeof(CanvasPaintingSkill), 1)]
    public partial class CanvasPaintingEfficiencySkill : Skill
    {
        public override string FriendlyName { get { return "Canvas Painting Efficiency"; } }
        public override string Description { get { return Localizer.Do(""); } }

        public static ModificationStrategy MultiplicativeStrategy =
            new MultiplicativeStrategy(new float[] { 1, 1 - 0.2f, 1 - 0.35f, 1 - 0.5f, 1 - 0.65f, 1 - 0.8f });
        public static ModificationStrategy AdditiveStrategy =
            new AdditiveStrategy(new float[] { 0, 0.2f, 0.35f, 0.5f, 0.65f, 0.8f });
        public static int[] SkillPointCost = { 2, 5, 10, 15, 25 };
        public override int RequiredPoint { get { return this.Level < this.MaxLevel ? SkillPointCost[this.Level] : 0; } }
        public override int PrevRequiredPoint { get { return this.Level - 1 >= 0 && this.Level - 1 < this.MaxLevel ? SkillPointCost[this.Level - 1] : 0; } }
        public override int MaxLevel { get { return 5; } }
    }
```

```  
    [Serialized]
    [RequiresSkill(typeof(CanvasPaintingEfficiencySkill), 1)]
    public partial class CanvasPaintingSpeedSkill : Skill
    {
        public override string FriendlyName { get { return "Canvas Painting Speed"; } }
        public override string Description { get { return Localizer.Do(""); } }

        public static ModificationStrategy MultiplicativeStrategy =
            new MultiplicativeStrategy(new float[] { 1, 1 - 0.2f, 1 - 0.35f, 1 - 0.5f, 1 - 0.65f, 1 - 0.8f });
        public static ModificationStrategy AdditiveStrategy =
            new AdditiveStrategy(new float[] { 0, 0.2f, 0.35f, 0.5f, 0.65f, 0.8f });
        public static int[] SkillPointCost = { 2, 2, 2, 2, 2 };
        public override int RequiredPoint { get { return this.Level < this.MaxLevel ? SkillPointCost[this.Level] : 0; } }
        public override int PrevRequiredPoint { get { return this.Level - 1 >= 0 && this.Level - 1 < this.MaxLevel ? SkillPointCost[this.Level - 1] : 0; } }
        public override int MaxLevel { get { return 5; } }
    }
```

## Part 6 - Making use of your new ‘Skills’

Make sure you go ahead and create some recipes or crafting stations for them to use. Here is an example of a paintbrush which requires the player to have level 1 in our new top level skill given by the line 

```
[RequiresSkill(typeof(CanvasPaintingSkill), 1)].
And the paintbrush benefits from efficiency and speed in our skill line.

    [RequiresSkill(typeof(CanvasPaintingSkill), 1)]
    public partial class PaintBrushRecipe : Recipe
    {
        public PaintBrushRecipe()
        {
            this.Products = new CraftingElement[]
            {
                new CraftingElement<PaintBrushItem>(2),
            };
            this.Ingredients = new CraftingElement[]
            {
                new CraftingElement<LogItem>(typeof(CanvasPaintingEfficiencySkill), 2, CanvasPaintingEfficiencySkill.MultiplicativeStrategy),
                new CraftingElement<FurPeltItem>(typeof(CanvasPaintingEfficiencySkill), 2, CanvasPaintingEfficiencySkill.MultiplicativeStrategy),
            };
            this.CraftMinutes = CreateCraftTimeValue(typeof(PaintBrushRecipe), Item.Get<PaintBrushItem>().UILink(), 0.5f, typeof(CanvasPaintingSpeedSkill));
            this.Initialize("Paint Brush", typeof(PaintBrushRecipe));
            CraftingComponent.AddRecipe(typeof(CarpentryTableObject), this);
        }
    }
```

Don’t forget to include the item definition for your item.

```
    [Serialized]
    [Weight(50)]
    public partial class PaintBrushItem :
    Item
    {
        public override string FriendlyName { get { return "Paint Brush"; } }
        public override string Description { get { return "Can be used in simple art."; } }

    }
```

## Part 7 - Icons

Making all the skills and professions have icons requires you to create items in Unity like you would for any item.
Each of the skills and the skillbook and skillscroll will need to be put into your Unity hierarchy. To do this follow the ceiling fan tutorial for creating the item icon.

![Unity Hierarchy Image](https://drive.google.com/uc?id=1IwJlYWTQ3VTmyASKE0RL1G0pUEB9K4Q6)

**End of Tutorial.** 

### Acknowledgements:

Thanks to the following people in assisting getting this tutorial out in any of it’s revisions…

**ZeelNightwolf**, for providing editing, information, and general moral support :)

**Strange Loop Games**, for providing the game, and the EcoModKit.
