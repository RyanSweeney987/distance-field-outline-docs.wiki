[Enable the plugin](https://docs.unrealengine.com/5.0/en-US/working-with-plugins-in-unreal-engine/) found under Rendering.

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Plugin_Location.png)

***

Make sure the rendering settings are set appropriately. Custom Depth-Stencil Pass under Postprocessing needs to be set to Enabled with Stencil.
![image](https://github.com/user-attachments/assets/b1ed6cdc-6718-4fff-999e-c47a54b90171)

The Custom Depth with TemporalAA Jitter option may have a change in quality depending on if you're using TAA, TSR etc or FXAA


***

Once enabled, you can set it up by going to Edit > Project Settings > Plugins > Distance Field Outline. Ensuring it's enabled, add an element to the Distance Field Settings array. (Because this is older documentation, your screen may look different but it should fundamentally have the same things)

![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Project_Settings.png)

***

The following settings are used by the example materials that come with the plugin - copy and paste these into your DefaultPlugin.ini file

For v1.2

`
[/Script/DistanceFieldOutlineSettings.DistanceFieldOutlineSettings]
bEnable=True
bAutomaticResize=False
bActiveStencilCheck=False
+DistanceFieldConfigs=(bEnable=True,OutlineSource=Stencil,StencilSourceConfig=(bUseStencilGroup=False,StencilIndex=1),RenderTargetSourceConfig=(SourceTexture=None,ProcessMaskSourceTexture=None),OutlineType=DistanceField,UpdateFrequency=EveryFrame,TargetFrameRate=60.000000,DistanceFieldConfig=(ExtraPasses=0,bSmoothPass=False,ProcessMaskSize=PMS_Disabled,MaxPixelDistance=PX_Full,OptimisationMethod=None,ScalingConfig=(DownsampleScale=1.000000,ScalingSampleFilter=Nearest,SamplingThreshold=0.500000)))
+DistanceFieldConfigs=(bEnable=True,OutlineSource=Stencil,StencilSourceConfig=(bUseStencilGroup=False,StencilIndex=2),RenderTargetSourceConfig=(SourceTexture=None,ProcessMaskSourceTexture=None),OutlineType=Simple,UpdateFrequency=EveryFrame,TargetFrameRate=60.000000,DistanceFieldConfig=(ExtraPasses=0,bSmoothPass=False,ProcessMaskSize=PMS_Disabled,MaxPixelDistance=PX_Simple,OptimisationMethod=None,ScalingConfig=(DownsampleScale=1.000000,ScalingSampleFilter=Nearest,SamplingThreshold=0.500000)))
+DistanceFieldConfigs=(bEnable=True,OutlineSource=Stencil,StencilSourceConfig=(bUseStencilGroup=False,StencilIndex=3),RenderTargetSourceConfig=(SourceTexture=None,ProcessMaskSourceTexture=None),OutlineType=DistanceField,UpdateFrequency=EveryFrame,TargetFrameRate=60.000000,DistanceFieldConfig=(ExtraPasses=0,bSmoothPass=False,ProcessMaskSize=PMS_Disabled,MaxPixelDistance=PX_Full,OptimisationMethod=None,ScalingConfig=(DownsampleScale=1.000000,ScalingSampleFilter=Nearest,SamplingThreshold=0.500000)))
+DistanceFieldConfigs=(bEnable=True,OutlineSource=Stencil,StencilSourceConfig=(bUseStencilGroup=False,StencilIndex=0),RenderTargetSourceConfig=(SourceTexture=None,ProcessMaskSourceTexture=None),OutlineType=DistanceField,UpdateFrequency=EveryFrame,TargetFrameRate=60.000000,DistanceFieldConfig=(ExtraPasses=0,bSmoothPass=False,ProcessMaskSize=PMS_2,MaxPixelDistance=PX_2,OptimisationMethod=None,ScalingConfig=(DownsampleScale=1.000000,ScalingSampleFilter=Nearest,SamplingThreshold=0.500000)))
`

If you have issues with the above, do the following.
Create a new distance field config and set the first (0) index like so:
![image](https://github.com/user-attachments/assets/db224836-e85a-418b-949e-41ff843a9959)

Create another and set the second (1) index like so:
![image](https://github.com/user-attachments/assets/63aadb12-1fd1-44fa-b15a-7dd90fb6e956)

Create another and set the third (2) index like so:
![image](https://github.com/user-attachments/assets/eda5e857-ee9e-454f-a8fe-56df3a590d69)

Create another and set the fourth (3) index like so:
![image](https://github.com/user-attachments/assets/bf14fbb4-525a-4a74-b010-d54bc044d371)

For v1.1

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