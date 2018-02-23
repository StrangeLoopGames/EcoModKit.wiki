This tutorial will cover setting up this multi-function Ceiling Fan / Light. 
  - Setting up icons
  - Setting up lights that play well with both Global Illumination
  - Setting up server item/object based on an existing server item
  - Using WorldObject.AnimationState to trigger custom animations
  - Setting up custom interactions and interaction tooltips

(Thank to Phlo for donating the model for this tutorial!)
[[/images/tutorial/CeilingFan.gif|Animated Ceiling Fan]]

Start a new Unity project and install Eco ModKit [[Installation]]

I usually copy and modify the Template scene by:
  - opening Assets/EcoModKit/TemplateScene
  - created a new folder Assets/Tutorial
  - File->Save Scene As -> Assets/Tutorial/Tutorial.unity

### Setting up the Icon
  - Create an icon in an image editing program (either draw one or take a screenshot of your model once it's done)
  - Select the icon file in unity and in the inspector tab change "Texture Type" to "Sprite (2D and UI)" then hit Apply at the bottom of the inspector tab.
  - Select the Items transform in the Hierarchy tab and enable it by checking the box top-left in the Inspector tab
    - If you can't see anything in the scene view Double click on Items in the Hierarchy tab to focus [More Scene Navigation Help](https://docs.unity3d.com/2017.3/Documentation/Manual/SceneViewNavigation.html)
  - Assign the Icon and fix the color tint: [[/images/tutorial/IconSetup.gif|Assign the Icon]]
  - Renamed SampleItem to CeilingFanItem and deleted SampleItem2

### Setting up the Object
  - Select the Objects transform in the Hierarchy tab and enable it by checking the box top-left in the Inspector tab
    - If you can't see anything in the scene view Double click on Objects in the Hierarchy tab to focus [More Scene Navigation Help](https://docs.unity3d.com/2017.3/Documentation/Manual/SceneViewNavigation.html)



