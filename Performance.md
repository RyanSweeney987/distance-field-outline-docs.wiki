Calculating the Distance Field is rather expensive, as such I've added a few ways to optimise the process.

# Max Pixel Distance
This reduces the number of passes required. This means you can still get a distance field but only up to the distance specified from the outline of the stencil. It is highly recommended to use this.

# Process Mask
This downsamples the stencil to create a mask that allows an early exit in the shaders. This step incurs an overhead so at lower resolution it can take as much if not more time than it saves. Can be set to be based on the Max Pixel Distance. If any DFO setting is using this value, all Simple (Single In/Out and Double) outlines will automatically use it even if the setting is disabled. Simple outlines using this will only use the first downsample level as anything more is redundant.

# Half JFA
This reduces the resolution by half and increases performance at the cost of quality. During upscaling a smoothing operation is performed. This option is good for thicker outlines.

# Performance Testing
I've performed some rudimentary performance testing. The setup is 1 object with a simple outline (single inside/outside or double) or 1 object with a distance field outline both with and without any of the optimisation options. And then the same again with 4 objects and 4 unique outlines active at the same time.

## Simple Outlines
From left to right, Simple unoptimised, Simple optimised, 4 Simple unoptimised, 4 Simple optimised outlines.
!()[]

