**Namespace:** Verdant

# class `Timer`
```csharp
public class Timer
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Time||
|Duration||
## Constructors
### public `Timer`
```csharp
public Timer(int duration, int startingTime = 0)
```


Initialize a new Timer.


Parameter|Description
---|---
int **`duration`** | The duration of the Timer (number of frames).
int **`startingTime`** = `0`

## Methods
### void `Tick`
```csharp
public void Tick()
```


Increase the recorded time of the Timer (mark the passage of a frame).


### bool `Check`
```csharp
public bool Check()
```


Check if the Timer has reached its duration.


**Returns:** Returns true if the current time is greater than or equal to the duration.

### bool `Consume`
```csharp
public bool Consume()
```


If the Timer has reached its duration, reset the time and return true.


**Returns:** Returnes true if the Timer has reached its duration. Otherwise, returns false.

### void `Reset`
```csharp
public void Reset()
```


Reset the Timer's current time.


