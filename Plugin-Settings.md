![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Project_Settings.png)

# Enable
Global enable for the plugin.

***

# Automatic Resize
Automatically resize the distance field render target. Can alternatively use the [UpdateResolution](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Blueprint-Functions#update-resolution) function found in the subsystem or if in the editor, the [refresh icon](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Editor#refresh-render-targets) in the top right

***

# Distance Field settings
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

### Max Pixel Distance
This is an optimisation for the Distance Field outline type. It limits the number of passes and in doing so only creates a distance field that extends the specified distance while improving performance. **Note:** If you pass in a value higher than the screen resolution, it will default to full resolution.