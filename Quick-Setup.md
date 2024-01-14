[Enable the plugin](https://docs.unrealengine.com/5.0/en-US/working-with-plugins-in-unreal-engine/) found under Rendering.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Plugin_Location.png)

***

Once enabled, you can set it up by going to Edit > Project Settings > Plugins > Distance Field Outline. Ensuring it's enabled, add an element to the Distance Field Settings array.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Project_Settings.png)

***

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

***

Set the Distance Field material node values to the appropriate values. Note: The Selected Outline Settings just lets you know which settings you have selected, these cannot be edited in the material node.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Distance_Field_Node_Settings.png)

***

Apply to your post-process volume and you're done!

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Result.png)