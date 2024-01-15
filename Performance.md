# This is a VERY rough set of test data

Values are captured on a laptop GTX 1070 @ 720p using RenderDoc on a packaged DebugGame exe. 

Note: Resolution doesn't have much of an impact on performance as it's more about the number of Jump Flood passes. The greater the distance field distance, the more passes are needed. 

The number of passes is 1 + Sqrt(MaxDistance). Max Distance is a power of 2. The 1 is for a pass to get the outline ready for running the Jump Flood passes.

Here's a breakdown of performance for the various settings as reported by RenderDoc

### Simple & fast passes
* Simple Outside - 50μs to 55μs
* Simple Inside - 50μs to 55μs
* Double (Simple In & Out) - 50μs & 55μs

***

### Distance field passes
* 2px - 165μs to 170μs
* 4px - 219μs to 222μs
* 8px - 290μs to 295μs
* 16px - 392μs to 396μs
* 32px - 503μs to 506μs
* 64px - 611 to 615
* 128px - 703 to 708
* 256px - 798 to 802
* 512px - 856 to 861
* 1024px - Performance is gained due to the limited resolution, can't do a full test past this