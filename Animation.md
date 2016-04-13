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
## Animation path
Complex animation can be achieved using `PathAnimation`:
```swift
let path = [
             AnimationPathFrameMake(Transform.move(220, my: 320 + 50 * sin(0.0)).scale(0.15, sy: 0.15), position: 0.0),
             AnimationPathFrameMake(Transform.move(180, my: 320 + 50 * sin(M_PI * 0.5)).scale(0.15, sy: 0.15), position: 0.25),
             AnimationPathFrameMake(Transform.move(140, my: 320 + 50 * sin(M_PI)).scale(0.15, sy: 0.15), position: 0.5),
             AnimationPathFrameMake(Transform.move(100, my: 320 + 50 * sin(M_PI * 1.5)).scale(0.15, sy: 0.15), position: 0.75),
             AnimationPathFrameMake(Transform.move(60, my: 320 + 50 * sin(M_PI * 2.0)).scale(0.15, sy: 0.15), position: 1.0)
		]
let pathAnimation = PathAnimation(observableValue: groupNode.posProperty,
                    path: path,
                    animationDuration: 3.0)

```
Path can be set as function of progress:
```swift
let animation = PathAnimation(observableValue: groupNode.posProperty,
                function: { t in
                              return Transform.move(50.0 + 300 * t, my: 100 + 50 * sin(M_PI * t * 6.0)).scale(0.15, sy: 0.15)
}, animationDuration: 6.0)
```
## Animations collection
Collections of animations support animation state related operations:
```swift
[
 animation1,
 animation2
].playAnimations()

[
 animation1,
 animation2
].pauseAnimations()

[
 animation1,
 animation2
].moveAnimationsToPosition(value)

[
 animation1,
 animation2
].removeAnimations()

```