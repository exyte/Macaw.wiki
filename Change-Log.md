## 0.9.1 (27 November 2017)
* [#226](../issues/226): Fixed carthage build issues
* [#170](../issues/170): Added basic CSS styles support for SVG
* [#205](../issues/205): Fixed skewX/skewY in SVG parser
* [#217](../issues/217): Fixed tap events for gradient-filled shapes
* Improved SVG support

## 0.9.0 (20 September 2017)
* Swift 4 Support

## 0.8.3 (14 September 2017)
* [#107](../issues/107): Added OSX Support
* [#112](../issues/112): Added ability to serialize `Node` to SVG
* [#127](../issues/112): Allowed to create an `Image` from `UIImage`
* [#48](../issues/48): Implemented utils for `Node` center rotation transform generation
* [#147](../issues/147): Fixed slow/choppy animation
* [#141](../issues/141): Fixed sequence of morphing animations
* [#136](../issues/136): Fixed issues with polygon animation 
* [#133](../issues/133): Fixed rotate animation when Node has translation 
* [#121](../issues/121): Fixed MacawView redrawing issue
* [#118](../issues/118): Avoided scaling during rotate animation
* [#111](../issues/111): Fixed ScaleAspectFit for non square SVG's
* [#90](../issues/90): Fixed Macaw.xcodeproj warnings

## 0.8.2 (5 May 2017)
* API extensions:
* * `Animation.state() -> AnimationState`
* * `Node.nodeBy(tag: String) -> Node?`
* * `Node.nodesBy(tag: String) -> [Node]`
* Fixed various memory leaks
* Fixed morphing cycle animation
* [#74](../issues/74): Improved linear gradient parsing
* [#110](../issues/110): Fixed Swift 3 Warnings
* [#120](../issues/120): Avoided stroke around shape during morphing animation
* [#119](../issues/119): Fixed image rotation
* [#115](../issues/115): Added touch events support for text nodes
* [#114](../issues/114): Fixed Polyline animation
* [#109](../issues/109): Corrected MacawView deinit

## 0.8.1 (16 Mar 2017)
* Morphing animation
* Translate SVG id attribute to Node.tag
* [#103](../issues/103): Touch API proposal
* [#104](../issues/104): Few issues with Touch events
* [#94](../issues/94): Add TouchEvent enhancement
* [#98](../issues/98): Can't rerun content animation bug
* [#102](../issues/102): Can't stop animation with delay bug
* [#100](../issues/100): Invalid line position after stopping animation bug
* [#99](../issues/99): OnComplete callback called on looped animation bug
* [#96](../issues/96): Blinking content animation bug
* [#97](../issues/97): Can't stop content animation bug
* [#95](../issues/95): After changing group content tap handle stopped working bug
* [#92](../issues/92): Easing.easeOut doesn't work correctly in content animation
* [#93](../issues/93): Can't clear group content bug

## 0.8.0 (27 Jan 2017)
* Get rid of RxSwift dependency. This library was too complicated for our modest needs. Check out [new events API](Getting-started#events) (even simpler now).
* Various SVG parser improvements
* [#62](../issues/62): Implemented [content animation](Content-animation)
* [#67](../issues/67): Introduced [SVGView](Render-SVG-file#svgview)
* [#68](../issues/68): Improved [SVGParser.parse API](Getting-started#svg)
* [#76](../issues/76): Implemented event bubbling
* [#81](../issues/81): Added `Animation.cycle` method with no arguments for infinite animation
* [#82](../issues/82): Fixed `Animation.autoreversed` issues
* [#53](../issues/53): Improved text bounds calculation for all baselines
* [#83](../issues/83): Avoided SVG blurring when scaled through animation
* [#80](../issues/80): Added easing example page
* [#77](../issues/77): Speeded up SVG parsing
* [#69](../issues/69): Fixed SVGView size and content bug
* [#72](../issues/72): Fixed few SVG parser issues

## 0.7.0 (19 Oct 2016)
* Public release
