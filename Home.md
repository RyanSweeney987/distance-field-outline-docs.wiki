![](https://github.com/RyanSweeney987/distance-field-outline-docs/blob/main/Images/Distance_Field_Logo_B.jpeg)

# INFORMATION HERE MAY BE DEPRECATED - UPDATING IT IS ONGOING

# Introduction
This is the official documentation for the Distance Field Outlines plugin available on the Epic Marketplace. Here you can find information on the setup and usage of the plugin as well as future development plans.

# Where to Buy
You can find the plugin on the Epic Marketplace [here](https://www.unrealengine.com/marketplace/en-US/product/429eac200faf4cb4ac3a0b96cd92bdaf).

# Content
* [Quick Setup](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Quick-Setup)
* [Plugin Settings](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Plugin-Settings)
* [Material Expressions](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Material-Expressions)
* [Blueprint Functions](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Blueprint-Functions)
* [Profiling](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Profiling)
* [Performance](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Performance)
* [Changelog](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Changelog)

# How It Works
Regarding how the plugin works, it creates a custom render pass that starts just before post-processing. In this pass, it gets the outline of the specified stencil and then performs the Jump Flood algorithm to get the Distance Field. The Distance Field is then accessed in a post-process material to create any manner of applicable effects.

# Future Development
* Investigate supportability for 5.0, 5.1
* Test for all platforms.
* Move to FREE plugin - Tool to take in a bitmask (black and white texture) and output a distance field texture.
* Included in 1.2 - Add the ability to pass in render target to create the distance field against - good for raindrops or other fullscreen effects?
* Included in 1.2 - Investigate ways to further improve performance. Such as using compute shaders.
* Move to FREE plugin - Game thread ran compute shader that can take in an array of values to generate a distance field from non-texture use cases
* Included in 1.2 - Allow access to the process mask in materials to allow for material cost improvements

# Demo
Windows will complain about the exe present in the demo. Be sure to scan the extracted folder with anti-virus/malware software to double-check.
[Download ZIP from Mega](https://mega.nz/file/BydnTTAD#2dwrfuCcnLax8lwi_Hc7nqpio-AW_7KzEhvM8MJigXU)

# Sources
Find all the sources [here.](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Sources)

# Socials
Be sure to check out my [YouTube channel](https://youtube.com/@Sweenus987?si=XbtYXxv8JASaEMeb) where I have a devlog on my tower defence game as well as UE5 tutorials.
You can find me sharing images of my game development progress on my [Instagram](https://www.instagram.com/sweenus987/).
I also have a [Patreon](https://www.patreon.com/sweenus987) if you wish to help support the development of the game as well as my other plugin/s whilst gaining access to various code snippets, smaller but potentially helpful plugins and early access to bigger plugins and the game.