**Namespace:** Verdant

# class `TransformState`
```csharp
public class TransformState
```


Modifies the way an Entity, Particle, etc. is rendered to the screen.
Effect can be either multiplicative (a.k.a "relative", Multiply=true) or absolute (Multiply=false).


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Multiply|Determines if the TransformState's properties should have a multiplicative effect.|
|Position|The position of the TransformState.|
|Width|The width of the TransformState.|
|Height|The height of the TransformState.|
|Angle|The rotation angle of the TransformState.|
## Constructors
### public `TransformState`
```csharp
public TransformState(bool mutliply = true)
```


Initialize a new TransformState.
By default, its properties will be initialized to not have any effect
(accounting for if the TransformState is multiplicative).


Parameter|Description
---|---
bool **`mutliply`** = `true` | Determines if the TransformState should have a multiplicative effect.

### public `TransformState`
```csharp
public TransformState(Vec2 position, float width, float height, float angle, bool multiply = true)
```


Initialize a new TransformState.


Parameter|Description
---|---
Vec2 **`position`** | The position of the TransformState.
float **`width`** | The width of the TransformState.
float **`height`** | The height of the TransformState.
float **`angle`** | The rotation angle of the TransformState.
bool **`multiply`** = `true` | Determiens if the TransformState should have a multiplicative effect.

## Methods
### TransformState `Copy`
```csharp
public TransformState Copy()
```


Create a new TransformState with the same properties as this one.


**Returns:** A new TransformState.

