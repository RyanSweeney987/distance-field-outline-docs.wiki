# 1.2 - In Development
* Added automatic toggling of render passes based on the stencil values existing in the previous frame - Active Stencil Check
* Added performance improvement option for distance fields - half the pixels get processed
* Added process mask to distance field output texture to help improve the performance of post-process materials
* Always creates an outline process mask, this improves performance on all simple outlines and initial outline pass for the JFA
* Refactored the process mask creation to improve maintainability
* Will add an option to use a render target instead of a stencil as a source
* Experiment with stencil pre-processing options for example: edge detection on the depth mask related to a stencil value so inside outlines can be created
* Look at adding the option to specify a range of stencil values to be included in a single pass

# 1.1 - Released
* Added optimisations, Max Process Distance & Half JFA
* Added more BP functions to change the settings from the game thread

# 1.0
Initial release-ready product