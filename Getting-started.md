# MacawView

MacawView is a main class used to embed Macaw scene into your Cocoa UI. It extends UIView and allow you to specify a scene. Usually you create your own view extended from MacawView with predefined scene:

```swift
class MyView: MacawView {

    required init?(coder aDecoder: NSCoder) {
        super.init(node: MyView.newScene(), coder: aDecoder)
    }

    private static func newScene() -> Node {
        return Text(text: "Hello World!", place: .move(dx: 100, dy: 100))
    }

}
```

# scene

Macaw allows you to build a 2D scene graph. There are 4 types of nodes which can be used to build your scene:
* Text - node for text rendering
* Image - raster image which can be rendered within a scene
* Shape - any geometry object
* Group - container used to group other nodes

## Node

Each node has common properties:
* `visible: Bool`
* `tag: [String]`
* `place: Transform`
* `opaque: Bool`
* `opacity: Double`
* `clip: Locus?`
* `effect: Effect?`

## Text

* `text: String`
* `font: Font?`
* `fill: Fill`
* `align: Align`
* `baseline: Baseline`

## Image
## Shape
## Group

# geometry
# draw
# effects
# animation
# events
# SVG

Macaw has built in SVG support. You could use `SVGParser.parse` method to read SVG file into Macaw scene. Feel free to combine SVG files, add animations/transforms and include it to another scene.