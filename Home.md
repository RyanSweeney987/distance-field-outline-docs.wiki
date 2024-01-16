# Introduction
This is the official documentation for the Distance Field Outlines plugin available on the Epic Marketplace. Here you can find information on the setup and usage of the plugin as well as future development plans.

# Content
* [Quick Setup](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Quick-Setup)
* [Project Settings](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Project-Settings)
* [Material Expressions](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Material-Expressions)
* [Blueprint Functions](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Blueprint-Functions)
* [Profiling](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Profiling)
* [Performance](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Performance)

# How It Works
In terms of how the plugin works, it creates a custom render pass that starts just before post-processing. In this pass, it gets the outline of the specified stencil and then performs the Jump Flood algorithm to get the Distance Field. The Distance Field is then accessed in a post-process material to create any manner of applicable effects.

# Future Development
* Investigate supportability for 5.0, 5.1 & 5.2
* Test for all platforms
* Implement an optional system that detects if a given actor (the player character) enters/exits a post-process volume using a material based on the distance field and automatically enables/disables the appropriate distance field pass.
* Add the ability to pass in custom texture/render target to calculate distance field against - good for raindrops or other fullscreen effects?
* Add option for 1+JFA variant, as sometimes there are errors but with the cost of an extra pass before the main Jump Flood passes, this error rate could be reduced.
* Investigate ways to further improve performance. Such as scaling the resolution of the whole pass.

# Demo
Windows will complain about the exe present in the demo. Be sure to scan the extracted folder with anti-virus/malware software to double-check.
[Download ZIP from Mega](https://mega.nz/file/Zv81UI7a#aWJ4zZPpGHhevhTL6SDRTnVbK-QntCoJ-sLL-4cOiWA)

# Socials
Be sure to check out my [YouTube channel](https://youtube.com/@Sweenus987?si=XbtYXxv8JASaEMeb) where I have a devlog on my tower defence game as well as UE5 tutorials.
You can find me sharing images of my game development progress on my [Instagram](https://www.instagram.com/sweenus987/).
I also have a [Patreon](https://www.patreon.com/sweenus987) if you wish to help support the development of the game as well as my other plugin/s whilst gaining access to various code snippets, smaller but potentially helpful plugins and early access to bigger plugins and the game.