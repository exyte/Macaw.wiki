We processed [SVG 1.1 Second Edition Test Suite](https://www.w3.org/Graphics/SVG/WG/wiki/Test_Suite_Overview#SVG_1.1_Second_Edition_Test_Suite:_16_August_2011) with Macaw, parsed and serialized into new SVG files, then converted these new SVG files and reference SVG into PNGs and compared them with ImageMagick and RMSE metric. To convert from SVG we used Google Chrome in both cases and defined it to be a reference/baseline renderer.

Test PASSES only if Diff value is less than 6%. 

## Macaw 0.9.0 Results

|Name                 |Percentage (%)|Absolute Value      |
|---------------------|--------------|--------------------|
|Total amount of tests| 100%          | 521                |
|Passed               | 16%           | 82                 |
|Failed               | 84%           | 439                |
|Failed to parse      | 29%           | 150                |

