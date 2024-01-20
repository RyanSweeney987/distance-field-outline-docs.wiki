Calculating the Distance Field is rather expensive, as such I've added a few ways to optimise the process.

# Max Pixel Distance
This reduces the number of passes required. This means you can still get a distance field but only up to the distance specified from the outline of the stencil. It is highly recommended to use this.

# Process Mask
This downsamples the stencil to create a mask that allows an early exit in the shaders. This step incurs an overhead so at lower resolution it can actually harm performance. If any of the DFO settings have it enabled it will be based on the Max Pixel Distance. Cannot be enabled when Max Pixel Distance is set to Fullscreen.

# Downscale
Downscales the entire pass. Performance at the cost of quality.

# Half JFA
Like downscaling, this reduces the resolution, and increases performance at the cost of quality