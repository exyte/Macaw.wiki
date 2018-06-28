## 0.9.2 (June 2018)
* [#33](../issues/33): Implement GaussianBlur effect rendering 
* [#34](../issues/34): Implement DropShadow effect rendering
* [#87](../issues/87): Support <svg> viewBox attribute 
* [#108](../issues/108): SVGView svgNode property made open var instead of fileprivate var
* [#116](../issues/116): Add shadow to Polyline 
* [#123](../issues/123): Parse SVG filters to Macaw effects
* [#161](../issues/161): Double tap and gesture priority 
* [#169](../issues/169): SVG incorrect stroke/fill color parsing bug
* [#172](../issues/172): Add support for fill-rule
* [#173](../issues/173): Implement elliptical Arc support in path SVG shape 
* [#185](../issues/185): Implement px m Stroke-dasharray 
* [#186](../issues/186): Support stroke-dashoffset in SVG parser, renderer, and serializer
* [#213](../issues/213): Managing events in case of overlapped views 
* [#216](../issues/216): Close Path not recognized if there is no space 
* [#218](../issues/218): Content Mode doesn't work  
* [#229](../issues/229): Characters warnings
* [#234](../issues/234): iOS minimal version set to 9.1 
* [#236](../issues/236): SVGView transparency
* [#238](../issues/238): LinearGradient: Init with stops 
* [#241](../issues/241): Text bounds not supporting font weight 
* [#249](../issues/249): Node Tap handler breaks after animating
* [#250](../issues/250): Bad position of a shape's group
* [#251](../issues/251): Getting Unsupported Locus 
* [#252](../issues/252): Provide useful API to access Node bounds 
* [#258](../issues/258): Quadratic path segments support
* [#260](../issues/260): Shape with no fill and stroke still rendered with default settings 
* [#261](../issues/261): "D" attribute of path parsed incorrectly 
* [#271](../issues/271): Ellipses don't seem to be rendering correctly 
* [#274](../issues/274): Fix rendering of Figma generated svgs
* [#276](../issues/276): macOS doesn't have UIBezierPath 
* [#284](../issues/284): Support Multi-tap and Long Press Gestures 
* [#285](../issues/285): Add method to MacawView to find node at specified location 
* [#289](../issues/289): defs section can be declared anywhere in SVG file
* [#303](../issues/303): RadialGradient. Stop Offset > 1 (IOS) 
* [#306](../issues/306): Named colors doesn't work in gradients 
* [#309](../issues/309): Style attribute "display" is being ignored 
* [#313](../issues/313): Gradients not parsing when they are not in <defs> group 
* [#318](../issues/318): Can't parse translate attributes if they contain \n 
* [#320](../issues/320): Add "currentColor" support
* [#323](../issues/323): Reverse shape animation doesn't work 
* [#325](../issues/325): Attribute "visibility" is ignored 
* [#328](../issues/328): Fill opacity > 1 is processed incorrectly
* [#335](../issues/335): Parse generic fonts from svg
* [#337](../issues/337): SVGParser: Apply font weight to custom fonts 
* [#342](../issues/342): Add percent support for svgSize 
* [#348](../issues/348): Attribute stroke-miterlimit is ignored 
* [#354](../issues/354): Paths with M are drawn incorrectly 
* [#356](../issues/356): Path's stroke-dasharray is reversed 
* [#374](../issues/374): Running animation ignoring the view's contentMode
* [#376](../issues/376): Parsing of a path should stop after unsupported symbols
* [#378](../issues/378): Gradient color in rgb() format is not being parsed 
* [#380](../issues/380): Parse negative numbers without leading space symbol
* [#406](../issues/406): RoundRect exports to SVG without coordinates 
* [#407](../issues/407): Shapes exports to SVG without their identifiers  
* [#418](../issues/418): SVG False After Animation 
* [#435](../issues/435): Missing initializer 'init(frame:)' in SVGView makes it unusable with IBDesignable 
* [#436](../issues/436): Fix image clip path 
* [#437](../issues/437): Fix transform on clipped images  
* [#440](../issues/440): Default SVG shape fill color is black  
* Add multitap
* Add Effect.dropShadow()
* Parse SVG filters: feOffset, feGaussianBlur, feColorMatrix
* Parse basic SVG masks and clips
* Add big SVG test suite with 30% coverage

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
