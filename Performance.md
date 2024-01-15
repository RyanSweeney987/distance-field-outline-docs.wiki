Values expressed are captured on a laptop GTX 1070 @ 720p. 

Note: Resolution doesn't have much of an impact on performance as it's more about the number of Jump Flood passes. The greater the distance field distance, the more passes are needed. 

The number of passes is 1 + Sqrt(MaxDistance). Max Distance is a power of 2. The 1 is for a pass to get the outline ready for running the Jump Flood passes.

Here's a breakdown of performance for the various settings as reported by RenderDoc

### Simple & fast passes
* Simple Outside - 50μs to 55μs
* Simple Inside - 50μs to 55μs
* Double (Simple In & Out) - 50μs & 55μs

***

### Distance field passes
* 2px -
* 4px -
* 8px - 290μs to 300μs - 4 passes
* 16px -
* 32px -
* 64px -
* 128px -
* 256px -
* 512px -
* 1024px -
* 2048px -
* 4096px -

* 