[Enable the plugin](https://docs.unrealengine.com/5.0/en-US/working-with-plugins-in-unreal-engine/) found under Rendering.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Plugin_Location.png)

***

Once enabled, you can set it up by going to Edit > Project Settings > Plugins > Distance Field Outline. Ensuring it's enabled, add an element to the Distance Field Settings array.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Project_Settings.png)

***

The following settings are used by the example materials that come with the plugin - copy and paste these into your DefaultPlugin.ini file

`
[/Script/DistanceFieldOutlineSettings.DistanceFieldOutlineSettings]
bEnable=True
bAutomaticResize=False
+DistanceFieldSettings=(bEnable=True,StencilIndex=1,OutlineType=DistanceField,ProcessMaskSize=PMS_16,MaxPixelDistance=PX_8,bHalfJFA=False)
+DistanceFieldSettings=(bEnable=True,StencilIndex=2,OutlineType=SinglePixelIn,ProcessMaskSize=PMS_Disabled,MaxPixelDistance=PX_Simple,bHalfJFA=False)
+DistanceFieldSettings=(bEnable=True,StencilIndex=3,OutlineType=SinglePixelOut,ProcessMaskSize=PMS_Disabled,MaxPixelDistance=PX_Simple,bHalfJFA=False)
+DistanceFieldSettings=(bEnable=True,StencilIndex=4,OutlineType=DoublePixel,ProcessMaskSize=PMS_Disabled,MaxPixelDistance=PX_Simple,bHalfJFA=False)
+DistanceFieldSettings=(bEnable=True,StencilIndex=5,OutlineType=DistanceField,ProcessMaskSize=PMS_128,MaxPixelDistance=PX_128,bHalfJFA=True)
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