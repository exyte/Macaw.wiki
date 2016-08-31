## MacawView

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

**TODO:** Because of [#40](../issues/40) and [#41](../issues/41), the real `newScene` looks as following:
```swift
    private static func newScene() -> Node {
        return Group(contents: [
            Text(
                text: "Hello World!",
                font: Font(),
                fill: Color.black,
                pos: .move(100, my: 100)
            )]
        )
    }

```

## scene

Macaw allows you to build a 2D scene graph. There are 4 node types which can be used to build your scene:
* Group - container used to group other nodes
* Text - node for text rendering
* Image - raster image which can be rendered within a scene
* Shape - any geometry object

## geometry
## draw
## effects
## animation
## events
## SVG

Macaw has built in SVG support. You could use `SVGParser.parse` method to read SVG file into Macaw scene. Feel free to combine SVG files, add animations/transforms and include it to another scene.