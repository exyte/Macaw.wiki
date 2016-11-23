# Render SVG file with Macaw
This tutorial shows how you can render SVG file with the Macaw library without writing any line of code.

_simulator screenshot_

## SVGView

The simplest way to render SVG file is to use `SVGView` that is a part of the Macaw library.

* Drop `View` from 'Object Library'
* Select `SVGView` class as a view class
* Specify SVG file name to render

_XCode screenshot + simulator_

## Content Mode

SVG is a powerful format that gives you an ability to build resizable graphics for different screens. To be ready for different screen sizes SVGView supports different content mods (such as 'Scale To Fill', 'Aspect Fit', 'Aspect Fill' etc). The content mode option is responsible for the visible area of the SVG image. Next picture describes different content mods for the same SVG file.

_ipad simulator screenshot with different content mods_
