This tutorial shows how to render SVG file with the Macaw library with zero lines of code.

_simulator screenshot_

## SVGView

The simplest way to render SVG file is to use `SVGView`.

* Drop `View` from 'Object Library'
* Select `SVGView` class as a view class
* Specify SVG file name to render

`SVGView` class is available since `v0.8.0`. For lower versions you could use [SVGParser](https://github.com/exyte/Macaw/blob/master/Source/svg/SVGParser.swift) directly.

_XCode screenshot + simulator_

## Content Mode

SVGView supports all default [content mods](https://developer.apple.com/reference/uikit/uiview/1622619-contentmode).

_ipad simulator screenshot with different content mods_
