**Namespace:** Verdant

# class `Vec2`
```csharp
public class Vec2
```


A 2D vector data type.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|X|The X coordinate.|
|Y|The Y coordinate.|
|Zero|A Vec2 representing (0.0, 0.0)|
## Constructors
### public `Vec2`
```csharp
public Vec2()
```


Initialize a new Vec2 with components (0, 0).


### public `Vec2`
```csharp
public Vec2(float x, float y)
```


Initialize a new Vec2.


Parameter|Description
---|---
float **`x`** | The x component.
float **`y`** | The y component.

## Methods
### Vec2 `Copy`
```csharp
public Vec2 Copy()
```


Create a new Vec2 with the same x and y as this Vec2.


**Returns:** A new Vec2, equal to this Vec2.

### bool `Equals`
```csharp
public override bool Equals(object obj)
```


Deep equality check.


**Returns:** True if the object is equal to this Vec2 (deep).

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

### float `Magnitude`
```csharp
public float Magnitude()
```


Calculate the magnitude of this Vec2.


**Returns:** The magnitude.

### float `Direction`
```csharp
public float Direction()
```


Calculate the direction of this Vec2.


**Returns:** The direction.

### float `DirectionOpposite`
```csharp
public float DirectionOpposite()
```


Calculate the opposite direction of this Vec2 (direction + Math.PI).


**Returns:** The opposite direction.

### Vec2 `Unit`
```csharp
public Vec2 Unit()
```


Calculate the unit vector of this Vec2.


**Returns:** A new Vec2 of the unit vector.

### Vec2 `Normal`
```csharp
public Vec2 Normal()
```


Calculate the normal vector of this Vec2.


**Returns:** A new Vec2 of the normal vector.

### float `Dot`
```csharp
public static float Dot(Vec2 a, Vec2 b)
```


Calculate the dot product of two Vec2s.


**Returns:** The dot product.

Parameter|Description
---|---
Vec2 **`a`** | The first Vec2.
Vec2 **`b`** | The second Vec2.

### float `Cross`
```csharp
public static float Cross(Vec2 a, Vec2 b)
```


Calculate the cross product of two Vec2s.


**Returns:** The cross product.

Parameter|Description
---|---
Vec2 **`a`** | The first Vec2.
Vec2 **`b`** | The second Vec2.

