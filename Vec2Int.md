**Namespace:** Verdant

# class `Vec2Int`
```csharp
public class Vec2Int
```


A 2D vector data type that stores only integer values.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|X|The X coordinate.|
|Y|The Y coordinate.|
|Zero|A Vec2Int representing (0, 0)|
## Constructors
### public `Vec2Int`
```csharp
public Vec2Int()
```


Initialize a new Vec2Int with components (0, 0).


### public `Vec2Int`
```csharp
public Vec2Int(int x, int y)
```


Initialize a new Vec2Int.


Parameter|Description
---|---
int **`x`** | The x component.
int **`y`** | The y component.

## Methods
### bool `Equals`
```csharp
public override bool Equals(object obj)
```


Deep equality check.


**Returns:** True if the object is equal to this Vec2Int (deep).

Parameter|Description
---|---
object **`obj`** | The object to compare to.

### int `GetHashCode`
```csharp
public override int GetHashCode()
```

### string `ToString`
```csharp
public override string ToString()
```

