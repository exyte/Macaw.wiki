## Animation
Basic use of animation:

```swift
let animation = Animation(observableValue: groupNode.posProperty,
			finalValue: Transform.move(100, my: 320).scale(0.075, sy: 0.075),
			animationDuration: 1.5)
```
Passing observable value as first argument with initial value to start animation from.
Start value is also customisable:
```swift
public required init(observableValue: ObservableValue<T>, startValue: T, finalValue: T, animationDuration: Double)
```
To start animation simply call:
```swift
macawView.addAnimation(animation)
```
It will start animating automatically.
Animation also can be ruled manually:
```swift
macawView.addAnimation(animation, autoPlay: false)

...

animation.play()

...

animation.pause()

```
Use `animation.remove()` to completely remove animation from queue

## Observing animation
Animation progress can be observed:
```swift
animation.currentProgress.addListener { (oldValue, newValue) in
...
}

```
And manually changed:
```swift
animation.moveToPosition(updatedValue)
```
Progress is a value between 0.0 and 1.0

## Animation Sequence
Animation objects can be sequenced
```swift
let sequence = [animation1,
                animation2,
                animation3].animationSequence()
```
Sequences support all animation operations
```swift
macawView.addAnimation(sequence, autoPlay: false)

...

sequence.play()
```

## Animation modificators
Animations support various modificators:
```swift
animation.revert()
animation.easeIn()
animation.easeOut()
animation.looped()
```
Modificators can be chained:
```swift
animation.revert().easeIn()
```
It is especially helpful with looped animations:
```swift
animation.looped().infiniteLoop()
animation.looped().loop(n) // n - number of animation loops
```
