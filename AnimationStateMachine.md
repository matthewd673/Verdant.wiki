**Namespace:** Verdant

# class `AnimationStateMachine`
```csharp
public class AnimationStateMachine
```


NOTE: The AnimationStateMachine API is incomplete and should not be used until it is updated.


**Navigate**
- [Structs](#structs)
- [Constructors](#constructors)
- [Methods](#methods)

## Structs
### struct `AnimationState`
```csharp
struct AnimationState
```

#### public `AnimationState`
```csharp
public AnimationState(Animation animation, int interruptFrame = -1, Action<string, Animation> startAction = null, Action<string, Animation> endAction = null, bool indefinite = false, string nextId = "")
```

Parameter|Description
---|---
Animation **`animation`**
int **`interruptFrame`** = `-1`
Action<string, Animation> **`startAction`** = `null`
Action<string, Animation> **`endAction`** = `null`
bool **`indefinite`** = `false`
string **`nextId`** = `""`

## Constructors
### public `AnimationStateMachine`
```csharp
public AnimationStateMachine()
```


Initialize a new AnimationStateMachine.


## Methods
### void `DefineAnimation`
```csharp
public void DefineAnimation(string id, Animation animation,
            int interruptFrame = -1, Action<string, Animation> startAction = null, Action<string, Animation> endAction = null, bool indefinite = false, string nextId = "")
```


Add a new Animation to the state machine, and define custom properties for it.


Parameter|Description
---|---
string **`id`** | The ID of the Animation to be used when playing and queuing.
Animation **`animation`** | The Animation to add.
int **`interruptFrame`** = `-1` | The earliest frame index that the Animation can be interrupted at.
Action<string, Animation> **`startAction`** = `null` | The Action that is invoked when the Animation is played.
Action<string, Animation> **`endAction`** = `null` | The Action that is invoked when the Animation ends.
bool **`indefinite`** = `false` | Determines if the Animation plays indefinitely (the state machine does not return to the default animation upon completion). If the Animation does not loop, the final frame will be rendered.
string **`nextId`** = `""` | The ID of an Animation to play upon completion.

### void `SetDefaultAnimation`
```csharp
public void SetDefaultAnimation(string id)
```


Mark an Animation within the state machine as the default, which will be played whenever an Animation ends.


Parameter|Description
---|---
string **`id`** | The ID of the Animation to mark default.

### void `Play`
```csharp
public void Play(string id, bool queueIfUninterruptable = true)
```


Play the Animation with the given ID.


Parameter|Description
---|---
string **`id`** | The ID of the Animation to play.
bool **`queueIfUninterruptable`** = `true` | If the current Animation cannot be interrupted, queue the given Animation to be played after.

### void `Queue`
```csharp
public void Queue(string id)
```


Queue the Animation with the given ID.


Parameter|Description
---|---
string **`id`** | The ID of the Animation to queue.

### void `ClearQueue`
```csharp
public void ClearQueue()
```


Clear the Animation queue.


### void `InvokeAnimationStart`
```csharp
void InvokeAnimationStart()
```


Perform the next step of the current Animation, and switch to the next appropriate Animation if necessary.


**Returns:** The current Texture2D frame of the current Animation.

### void `InvokeAnimationEnd`
```csharp
void InvokeAnimationEnd()
```

### Animation `GetCurrentAnimation`
```csharp
public Animation GetCurrentAnimation()
```


Get the Animation that is currently playing.


**Returns:** The Animation currently playing.

