# 1.2 - In Development - Targeted mid May 2024
* Added automatic toggling of render passes based on the stencil values existing in the frame - Active Stencil Check
* Added performance improvement option for distance fields - half the pixels get processed
* Added process mask to distance field output texture to help improve the performance of post-process materials
* Always creates an outline (smallest level of process mask) process mask, this improves performance on all simple outlines and initial outline pass for the JFA
* Refactored the process mask creation to improve maintainability
* Added checkerboard rendering as an optimisation method (works similar to Half JFA but less aggressive) - improves performance at the cost of accuracy
* Added option to scale the render target down to 1% of the base resolution - improves performance at the cost of quality
* Added option to specify a group of stencils that can be merged for a single distance field outline
* Supports UE 5.4
* Added option to use a render target instead of a stencil as a source

----- BREAKING CHANGES -----
* Config for distance field array elements renamed from "DistanceFieldSettings" to "DistanceFieldConfigs" to better reflect naming.

----- INVESTIGATE -----
* If there's any issues with motion blur and the motion vector buffer

----- EXPERIMENTING -----
* Preprocess the depth for the stencil with an edge detection kernel so that any internal 2lines may be found
* Optimisation to allow it to run every 'n' frames or at a target 'n' frame rate
* Allow render target sources to have on-demand updating

-------------------------------------------------------------------------------------------

# 1.1 - Released
* Added optimisations, Max Process Distance & Half JFA
* Added more BP functions to change the settings from the game thread

-------------------------------------------------------------------------------------------

# 1.0
Initial release-ready product