## Bug fixing

[Bugs](https://github.com/exyte/Macaw/labels/bug) usually are high priority tasks. Also we're scheduling several major [features](https://github.com/exyte/Macaw/labels/enhancement) to be implemented in each release.

## 100% SVG 1.1 support

Dozens of open tasks related to better SVG support: https://github.com/exyte/Macaw/labels/SVG<br>
Current status of W3C Test Coverage: https://github.com/exyte/Macaw/blob/master/MacawTests/w3c-test-suite.md

Complex features that need to be implemented for 100% SVG support:
* [Scripts](https://www.w3.org/TR/SVG11/script.html#ScriptElement)
* [Interactivity](https://www.w3.org/TR/SVG11/interact.html)
* [Styling](https://www.w3.org/TR/SVG11/styling.html#StyleElement)
* [Animation](https://www.w3.org/TR/SVG11/animate.html#AnimateElement)
* [Filters](https://www.w3.org/TR/SVG11/filters.html)

## SVG Rendering Tests

Currently Macaw tests cover only SVG parsing, but rendering checked manually. We need to find a good way to verify rendering automatically as well.

**Status Update:** the work started https://github.com/exyte/Macaw/pull/445

## Built-in Zooming Feature

This is the most frequently requested feature. Here is open issues:
* [#405](https://github.com/exyte/Macaw/issues/405): Can't get svgNode property in SVGView
* [#426](https://github.com/exyte/Macaw/issues/426): How to scale SVGView
* [#428](https://github.com/exyte/Macaw/issues/428): SVG render speed is very slow
* [#513](https://github.com/exyte/Macaw/issues/513): SVG pinch/zoom performance?
* [#531](https://github.com/exyte/Macaw/issues/531): Scrollable Scene.
* [#550](https://github.com/exyte/Macaw/issues/550): SVG rerendering after applying CGAffineTransform(scaleX: 2.0, y: 2.0) on MacawView
* [#552](https://github.com/exyte/Macaw/issues/552): [Question] How to scroll to specific point of scrollview?

**Status Update:** assigned to [@ystrot](https://github.com/ystrot)

## Documentation

Related topics:
* [#197](https://github.com/exyte/Macaw/issues/197): Documentation
* [#219](https://github.com/exyte/Macaw/issues/219): No documentation

## tvOS support

Related topics:
* [#275](https://github.com/exyte/Macaw/issues/275): tvOS support

## Widgets

Originally we planed to use scene graph as a basis for custom widgets library. There is no work done in this area yet, however it might be a great expansion.