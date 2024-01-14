# Introduction
This is the official documentation for the Distance Field Outlines plugin available on the Epic Marketplace. Here you can find information on the setup and usage of the plugin as well as future development plans.

## How It Works
In terms of how the plugin works, it creates a custom render pass that starts just before post-processing. In this pass, it gets the outline of the specified stencil and then performs the Jump Flood algorithm to get the Distance Field. The Distance Field is then accessed in a post-process material to create any manner of applicable effects.

# Contents

* [Quick Setup](https://github.com/RyanSweeney987/distance-field-outline-docs/wiki/Quick-Setup)
* [Project Settings]()
* [Material Expressions]()
* [Blueprint Functions]()