**Namespace:** Verdant

# class `Timer`
```csharp
public class Timer
```


Counts milliseconds and triggers a callback when its finished.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Running|Shows if the Timer is currently running.|
|ElapsedTime|The milliseconds that have elapsed since the Timer has started.|
|Duration|The duration the Timer runs for.|
## Constructors
### public `Timer`
```csharp
public Timer(float duration, TimerCallback callback, float startingTime = 0)
```


Initialize a new Timer.


Parameter|Description
---|---
float **`duration`** | The duration of the Timer (milliseconds).
TimerCallback **`callback`**
float **`startingTime`** = `0` | The time value to start the Timer at.

## Methods
### void `TickAll`
```csharp
static internal void TickAll(float deltaTime)
```

Parameter|Description
---|---
float **`deltaTime`**

### void `Tick`
```csharp
internal void Tick(float deltaTime)
```


Increase the recorded time of the Timer. When Timer.Start() is called, the current Scene will tick this timer automatically.
The Scene's DeltaTime value.

Parameter|Description
---|---
float **`deltaTime`** | The Scene's DeltaTime value.

### void `Start`
```csharp
public void Start()
```


Start the Timer.


### void `Stop`
```csharp
public void Stop()
```


Stop the Timer. Its elapsed time will not be reset.


### void `Consume`
```csharp
public void Consume()
```


If the Timer has reached its duration, reset the time and trigger the callback.


### void `Reset`
```csharp
public void Reset()
```


Reset the Timer's current time. If the Timer is running, it will continue running.


