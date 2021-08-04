**Namespace:** IsoEngine

# class `Camera`
```csharp
public class Camera
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Camera`
```csharp
public Camera(int w, int h)
```

Parameter|Description
---|---
int **`w`**
int **`h`**

### public `Camera`
```csharp
public Camera(Vec2 pos, int w, int h)
```

Parameter|Description
---|---
Vec2 **`pos`**
int **`w`**
int **`h`**

## Methods
### void `Update`
```csharp
public void Update()
```

### void `CenterOnEntity`
```csharp
public void CenterOnEntity(Entity e)
```

Parameter|Description
---|---
Entity **`e`**

### Vec2 `ScreenToWorldPos`
```csharp
public Vec2 ScreenToWorldPos(float x, float y)
```

Parameter|Description
---|---
float **`x`**
float **`y`**

### Vec2 `ScreenToWorldPos`
```csharp
public Vec2 ScreenToWorldPos(Vec2 screenPos)
```

Parameter|Description
---|---
Vec2 **`screenPos`**

### Vec2 `MouseToWorldPos`
```csharp
public Vec2 MouseToWorldPos()
```

### Vec2 `WorldToScreenPos`
```csharp
public Vec2 WorldToScreenPos(float x, float y)
```

Parameter|Description
---|---
float **`x`**
float **`y`**

### Vec2 `WorldToScreenPos`
```csharp
public Vec2 WorldToScreenPos(Vec2 worldPos)
```

Parameter|Description
---|---
Vec2 **`worldPos`**

### void `SetShake`
```csharp
public void SetShake(float strength, int duration)
```

Parameter|Description
---|---
float **`strength`**
int **`duration`**

### bool `IsShaking`
```csharp
public bool IsShaking()
```

### void `ApplyShake`
```csharp
void ApplyShake()
```

### Vec2 `GetRenderPos`
```csharp
public Vec2 GetRenderPos()
```

