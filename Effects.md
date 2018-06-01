You can now add shadows to shapes. Use default value:
```swift
Shape(form: Circle(cx: 0, cy: 0, r: 150), fill: Color.purple, effect: Effect.dropShadow())
```

![](https://i.imgur.com/jiWI2A6.png)

Or specify your own values:
```swift
let circle = Shape(form: Circle(cx: 50, cy: 50, r: 50), fill: Color.purple)
circle.effect = Effect.dropShadow(dx: 10, dy: 10, radius: 5, color: .green)
```
![](https://i.imgur.com/ORMxuPh.png)