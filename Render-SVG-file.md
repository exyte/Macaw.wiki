This tutorial shows how to render SVG file in iOS with the Macaw library with zero lines of code.

<img src="https://www.dropbox.com/s/x9ksjev5vjl4543/tiger.png?dl=1" width="600">

## SVGView

The simplest way to render SVG file is to use `SVGView`.

* Drop `View` from 'Object Library'
* Select `SVGView` class as a view class
* Specify SVG file name to render

`SVGView` class is available since `v0.8.0`. For lower versions you could use [SVGParser](https://github.com/exyte/Macaw/blob/master/Source/svg/SVGParser.swift) directly.

<img src="https://www.dropbox.com/s/hfhhfzu4a0q4kuk/xcode.png?dl=1" width="600">

## Content Mode

SVGView supports all default [content modes](https://developer.apple.com/reference/uikit/uiview/1622619-contentmode).

<img src="https://www.dropbox.com/s/sc79lr7j3d7n74b/contentMode.png?dl=1" width="800">
