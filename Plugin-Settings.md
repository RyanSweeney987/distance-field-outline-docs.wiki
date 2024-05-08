![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Project_Settings.png)

# v1.2 Settings

## Enable
Global enable for the plugin.

***

## Automatic Resize
Automatically resize the distance field render target. Can alternatively use the [UpdateResolution](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Blueprint-Functions#update-resolution) function found in the subsystem or if in the editor, the [refresh icon](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Editor#refresh-render-targets) in the top right

***

## Active Stencil Check
Runs an extra pass to automatically detect what stencils are present in the viewport. Distance Fields that use a render target as a source are exempt from this.

***

## Distance Field Configs
This array sets up which stencils to use and what kind of outline type is required.

### Enable
Local enable for the specific distance field pass.

### Outline Source
Enum that selects which source to use for the creation of the distance fields
* Stencil
* Render Target

### Stencil Source Config
Shown if _Outline Source_ is _Stencil_

#### Use Stencil Group?

#### Stencil (Group) Index

### Render Target Source Config
Shown if _Outline Source_ is _Render Target_

#### Source Texture

#### Source Process Mask Texture

### Outline Type
* Simple
* Distance Field

### Update Frequency
* Every Frame
* Target Frame Rate
* On Demand

### Distance Field Config
Shown only if _Outline Type_ is _Distance Field_

#### Extra Passes

#### Smooth Pass

#### Process Mask Size

#### Max Pixel Distance

#### Optimisation Method
* None
* Half JFA
* Checkerboard JFA

#### Scaling Config

##### Downsample Scale

##### Scaling Sample Filter
* Nearest
* Bi-linear
* Tri-linear

##### Scaling Threshold

# v1.1 Settings

## Enable
Global enable for the plugin.

***

## Automatic Resize
Automatically resize the distance field render target. Can alternatively use the [UpdateResolution](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Blueprint-Functions#update-resolution) function found in the subsystem or if in the editor, the [refresh icon](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Editor#refresh-render-targets) in the top right

***

## Distance Field settings
This array sets up which stencils to use and what kind of outline type is required.

### Enable
Local enable for the specific distance field pass.

### Stencil Index
The stencil that is used to generate the distance field.

### Outline Type
* Distance Field - self-explanatory.
* Single Pixel Inside - uses a very fast shader pass to generate an outline a single pixel thick just inside of the stencil.
* Single Pixel Outside - like above except just outside.
* Double Pixel - a combination of both single-pixel options.

### Process Mask Size
By downsampling the stencil buffer, the result can be used to then indicate an early exit for the Distance Field or Simple outline passes. 

Notes: 
* Each downsample pass also extends the coverage as opposed to being a direct downsample.
* Low screen resolutions may incur a performance penalty, so test appropriately.
* If this setting is set on any Distance Field entry, all simple outlines (Single/Double) will automatically use this as the cost would be "free". The value for those will also be set to the lowest value.

### Max Pixel Distance
This is an optimisation for the Distance Field outline type. It limits the number of passes and in doing so only creates a distance field that extends the specified distance while improving performance. 

**Note:** If you pass in a value higher than the screen resolution, it will default to full resolution.

### Half JFA
This is an optimisation for the Distance Field outline type. The pass is run at half resolution then upscaled and smoothed for the final result.
Good for soft or extra thick outlines.



