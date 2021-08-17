**Namespace:** IsoEngine

# class `TransformAnimation`
```csharp
public class TransformAnimation
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `TransformAnimation`
```csharp
public TransformAnimation(TransformState from, TransformState to, int duration)
```


Initialize a new TransformAnimation.


Parameter|Description
---|---
TransformState **`from`** | The beginning TransformState.
TransformState **`to`** | The ending TransformState.
int **`duration`** | The duration of the animation (number of frames).

## Methods
### TransformState `CalculateIntervals`
```csharp
TransformState CalculateIntervals(TransformState from, TransformState to, int duration)
```


Given a beginning and ending TransformState, and a duration, calculate the intervals that each property will change at.


**Returns:** A TransformState containing the intervals that each property should change at.

Parameter|Description
---|---
TransformState **`from`** | The beginning TransformState.
TransformState **`to`** | The ending TransformState.
int **`duration`** | The duration of the animation (number of frames).

### TransformState `Animate`
```csharp
public TransformState Animate()
```


Perform the next step of the animation, and return a TransformState representing the current state.


**Returns:** A TransformState representing the current state of the animation.

### TransformState `GetCurrentFrame`
```csharp
public TransformState GetCurrentFrame()
```


Get the current state of the animation without performing any animation.


**Returns:** A TransformState representing the current state of the animation.

### void `Reset`
```csharp
public void Reset()
```


Reset the animation to its original state.


### TransformState `CaptureState`
```csharp
public static TransformState CaptureState(Entity e)
```


Create a TransformState from the current values of a given Entity.


**Returns:** A TransformState representing the Entity's current state.

Parameter|Description
---|---
Entity **`e`** | The Entity to read from.

