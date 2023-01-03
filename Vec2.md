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
|X||
|Y||
|Zero||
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

Parameter|Description
---|---
object **`obj`**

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

### float `Direction`
```csharp
public float Direction()
```

### float `DirectionOpposite`
```csharp
public float DirectionOpposite()
```

### Vec2 `Unit`
```csharp
public Vec2 Unit()
```

### Vec2 `Normal`
```csharp
public Vec2 Normal()
```

### float `Dot`
```csharp
public static float Dot(Vec2 a, Vec2 b)
```

Parameter|Description
---|---
Vec2 **`a`**
Vec2 **`b`**

### float `Cross`
```csharp
public static float Cross(Vec2 a, Vec2 b)
```

Parameter|Description
---|---
Vec2 **`a`**
Vec2 **`b`**

