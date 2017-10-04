We processed [SVG 1.1 Second Edition Test Suite](https://www.w3.org/Graphics/SVG/WG/wiki/Test_Suite_Overview#SVG_1.1_Second_Edition_Test_Suite:_16_August_2011) with Macaw, parsed and serialized into new SVG files, then converted these new SVG files and reference SVG into PNGs and compared them with ImageMagick and RMSE metric. To convert from SVG we used Google Chrome in both cases and defined it to be a reference/baseline renderer.

Test PASSES only if Diff value is less than 6%. 

## Macaw 0.9.0 Results

Data for Parse -> Render in Macaw -> Save Image -> Compare with reference cycle:

|Name                 |Percentage (%) |Absolute Value      |
|---------------------|---------------|--------------------|
|Total amount of tests| 100%          | 521                |
|Passed               | 11%           | 56                 |
|Failed               | 89%           | 465                |
|Failed to parse      | 29%           | 151                |


Data for Parse -> Serialize -> Render SVG in Chrome -> Compare with reference cycle:

|Name                 |Percentage (%) |Absolute Value      |
|---------------------|---------------|--------------------|
|Total amount of tests| 100%          | 521                |
|Passed               | 16%           | 82                 |
|Failed               | 84%           | 439                |
|Failed to parse      | 29%           | 150                |

# How To Run SVG 1.1 Test Harness

First you will need to checkout `task/test-svg-coverage` branch from Macaw main repository.

## Install prerequisites:
* Python 2.7
```
brew install python
```

* Selenium and ChromeDriver
```
brew install chromedriver
pip install selenium
```

## Running Test Harness

1. Go to Macaw/MacawTests/scripts and do sanity check to make sure that everything is OK:
```
./sanity-check.sh
```

Fix errors if there are any. Script will also try to fix possible problems, e.g. create missing folders.

2. Open Macaw project in Xcode and run execute `MacawSVGTestSuite`.
TODO: Finish script to automate this step.