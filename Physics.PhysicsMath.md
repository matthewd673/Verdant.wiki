**Namespace:** Verdant.Physics

# class `PhysicsMath`
```csharp
internal static class PhysicsMath
```

**Navigate**
- [Properties](#properties)
- [Structs](#structs)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Min||
|Max||
|ColVertex||
|Overlap||
|Penetration||
|Axis||
|Vertex||
## Structs
### struct `ShapeProjection`
```csharp
internal struct ShapeProjection
```

#### public `ShapeProjection`
```csharp
public ShapeProjection(float min, float max, Vec2 colVertex)
```

Parameter|Description
---|---
float **`min`**
float **`max`**
Vec2 **`colVertex`**

### struct `SATResult`
```csharp
public struct SATResult
```


The result of a SAT calculation.


#### public `SATResult`
```csharp
public SATResult(bool overlap, float penetration, Vec2 axis, Vec2 vertex)
```


Initialize a new SATResult.


Parameter|Description
---|---
bool **`overlap`** | Indicates if the two Bodies are colliding.
float **`penetration`** | The penetration depth.
Vec2 **`axis`** | The axis.
Vec2 **`vertex`** | The contact vertex.

## Constructors
## Methods
### ShapeProjection `ProjectShapeOntoAxis`
```csharp
internal static ShapeProjection ProjectShapeOntoAxis(Vec2 axis, Shape shape)
```

Parameter|Description
---|---
Vec2 **`axis`**
Shape **`shape`**

### int `GetShapeAxes`
```csharp
internal static int GetShapeAxes(Shape shape)
```

Parameter|Description
---|---
Shape **`shape`**

### void `SetCircleVerticesAlongAxis`
```csharp
internal static void SetCircleVerticesAlongAxis(Vec2 axis, Shape shape)
```

Parameter|Description
---|---
Vec2 **`axis`**
Shape **`shape`**

### Vec2 `ClosestVertexToPoint`
```csharp
internal static Vec2 ClosestVertexToPoint(Shape shape, Vec2 p)
```

Parameter|Description
---|---
Shape **`shape`**
Vec2 **`p`**

### Vec2[] `FindAxes`
```csharp
internal static Vec2[] FindAxes(Shape a, Shape b)
```

Parameter|Description
---|---
Shape **`a`**
Shape **`b`**

### SATResult `SAT`
```csharp
public static SATResult SAT(Shape a, Shape b)
```


Check for intersection between two Bodies according to the Separate Axis Theorem.


Parameter|Description
---|---
Shape **`a`** | The first Body.
Shape **`b`** | The second Body.

### Matrix `CalculateRotMatrix`
```csharp
internal static Matrix CalculateRotMatrix(float angle)
```

Parameter|Description
---|---
float **`angle`**

