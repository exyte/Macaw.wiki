# MacawView

MacawView is a main class used to embed Macaw UI into your Cocoa interface. It extends UIView and can be used as a custom class for a view. Usually you create your own view extended from the MacawView with predefined structure:

```swift
import Macaw

class MyView: MacawView {

	required init?(coder aDecoder: NSCoder) {
		let text = Text(text: "Hello, World!", place: .move(dx: 145, dy: 100))
		super.init(node: text, coder: aDecoder)
	}

}
```

<img src="https://www.dropbox.com/s/o4xe3eezk4zv901/macaw-readme-001.png?dl=1" width="475">

# scene

Macaw allows you describe your interface as a combination of text, images and geometry objects. Such combination is called a [scene graph](https://en.wikipedia.org/wiki/Scene_graph), or just a scene. Let's go through the all elements we can use to define a scene.

### Shape

Shape is a node in a scene representing geometry element. It has three major properties:
* `form` - is it rectangle, circle, polygon or whatever else?
* `fill` - colors inside the shape
* `stroke` - colors of the border around the shape

Let's take a look at a simple shape:

```swift
class MyView: MacawView {

    required init?(coder aDecoder: NSCoder) {
        let shape = Shape(form: Rect(x: 100, y: 75, w: 175, h: 30),
                          fill: Color(val: 0xfcc07c),
                          stroke: Stroke(fill: Color(val: 0xff9e4f), width: 2))
        super.init(node: shape, coder: aDecoder)
    }

}
```

<img src="https://www.dropbox.com/s/nofv63qzmoqdnus/howto-shape-1.png?dl=1" width="475">

Macaw is using [Cocoa coordinate system](https://developer.apple.com/library/content/documentation/General/Conceptual/Devpedia-CocoaApp/CoordinateSystem.html). For instance, in the example above we draw a rectangle at `x=100` and `width=175` which horizontally center it on the iPhone 6/6S screen. To support various screen sizes you have two options:
* use fixed size for your view and align it on a device using Cocoa layout manager
* layout scene on your own using actual size. Fortunately, vector graphics used by Macaw is highly scalable.

We just draw a simple rectangle, however Macaw has various geometry primitives you can use:

<img src="https://www.dropbox.com/s/k75wmf11e9rp4hx/macaw-howto-003.png?dl=1" width="487">

For example, let's change our example to use round rectangle:
```swift
let shape = Shape(
    fill: Color(val: 0xfcc07c),
    form: RoundRect(
        rect: Rect(x: 100, y: 75, w: 175, h: 30),
        rx: 5, ry: 5))
```

<img src="https://www.dropbox.com/s/pz15oibsbqncbiv/howto-shape-2.png?dl=1" width="475">

Macaw allows to use declarative style for scene definition as well as functional style. For example, that's how the code above will look like in the functional style:

```swift
let shape = Rect(x: 100, y: 75, w: 175, h: 30).round(r: 5).fill(with: Color(val: 0xfcc07c))
```

Use a style which makes your code easier to read.

### Text

Another basic node in our scene is Text. It has following properties:
* `text` - the string we would like to display
* `fill` - text color
* `font` - name/size of a text font
* `align`/`baseline` - properties used to align text on the screen

Let's draw some text:

```swift
class MyView: MacawView {

    required init?(coder aDecoder: NSCoder) {
        let text = Text(text: "Sample",
                        font: Font(name: "Serif", size: 72),
                        fill: Color.blue)
        super.init(node: text, coder: aDecoder)
    }

}
```

<img src="https://www.dropbox.com/s/cke4jtyi5k1tdx0/howto-text-1.png?dl=1" width="475">



### Image

### Group

### Temp

```swift
private static func newScene() -> Node {
	// node for text rendering
	let text = Text(
		// specify a text
		text: "Some text",
		// font name/size or skip this property to use default system font
		font: Font(name: "Serif", size: 21),
		// text color, black by default
		fill: Color.green,
		// baseline used to align text vertically, top by default
		baseline: .bottom)

	// node for geometry objects
	let shape = Shape(
		// Macaw has various geometry primitives, for example rectangle
		form: Rect(w: 100, h: 30),
		// filled with some color
		fill: Color.fuchsia,
		// and/or having some border
		stroke: Stroke(fill: Color.blue, width: 2))

	// node for raster image
	let image = Image(
		// path to a file
		src: "macaw.png",
		// scale image to match width=100
		w: 100,
		// affine transformation used to place node relative to its parent
		place: .move(dx: 0, dy: 35))

	// container node used to group other nodes
	return Group(
		// specify array of nodes to group
		contents: [text, shape, image],
		// apply properties, common for all children, for example place, opacity, etc.
		place: .move(dx: 100, dy: 100))
}
```

That's how it looks:

<img src="https://www.dropbox.com/s/ifigfobhf8s829y/macaw-howto-001.png?dl=1" width="487">

# events

```swift
private static func newScene() -> Node {
	let shape = Shape(form: Rect(x: 100, y: 100, w: 100, h: 100), fill: Color.blue)
	_ = shape.onTap.subscribeNext { tap in
		shape.place = shape.place.move(dx: 10, dy: 0)
	}
	return shape
}
```

<img src="https://www.dropbox.com/s/tqz6msaobp1bqp3/macaw-howto-002.gif?dl=1">

# animation

Animation is a process of changing scene properties in time.

# SVG

Macaw has built in SVG support. You could use `SVGParser.parse` method to read SVG file into Macaw scene.

```swift
class SVGTigerView: MacawView {

	required init?(coder aDecoder: NSCoder) {
		super.init(node: SVGParser.parse(path: "tiger"), coder: aDecoder)
	}

}
```

<img src="https://www.dropbox.com/s/p84o7komopmb2yn/macaw-howto-004.png?dl=1" width="487">

Feel free to combine SVG files, add animations/transforms and include it to another scene.