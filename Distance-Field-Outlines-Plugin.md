# Introduction
This is the official documentation for the Distance Field Outlines plugin available on the Epic Marketplace. Here you can find information on the setup and usage of the plugin as well as future development plans.

## How It Works
In terms of how the plugin works, it creates a custom render pass that starts just before post-processing. In this pass, it gets the outline of the specified stencil and then performs the Jump Flood algorithm to get the Distance Field. The Distance Field is then accessed in a post-process material to create any manner of applicable effects.

# Contents
[[/Quick_Setup]]

# Quick Setup
[Enable the plugin](https://docs.unrealengine.com/5.0/en-US/working-with-plugins-in-unreal-engine/) found under Rendering.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Plugin_Location.png)



Once enabled, you can set it up by going to Edit > Project Settings > Plugins > Distance Field Outline. Ensuring it's enabled, add an element to the Distance Field Settings array.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Project_Settings.png)



The following settings are used by the example materials that come with the plugin - copy and paste these into your DefaultPlugin.ini file

`[/Script/DistanceFieldOutlineSettings.DistanceFieldOutlineSettings]
bEnable=True
bAutomaticResize=True
+DistanceFieldSettings=(bEnable=True,StencilIndex=1,OutlineType=DistanceField,MaxPixelDistance=PX_8)
+DistanceFieldSettings=(bEnable=True,StencilIndex=1,OutlineType=SinglePixelIn,MaxPixelDistance=PX_Full)
+DistanceFieldSettings=(bEnable=True,StencilIndex=1,OutlineType=SinglePixelOut,MaxPixelDistance=PX_Full)
+DistanceFieldSettings=(bEnable=True,StencilIndex=1,OutlineType=DoublePixel,MaxPixelDistance=PX_Full)
+DistanceFieldSettings=(bEnable=True,StencilIndex=1,OutlineType=DistanceField,MaxPixelDistance=PX_Full)
`

Then create a material that uses the Distance Field material node and make sure the Blendable Location is set to Before Tonemapping to avoid jittering.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Material_Example.png)
![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Blendable_Location.png)



Set the Distance Field material node values to the appropriate values. Note: The Selected Outline Settings just lets you know which settings you have selected, these cannot be edited in the material node.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Distance_Field_Node_Settings.png)



Apply to your post-process volume and you're done!