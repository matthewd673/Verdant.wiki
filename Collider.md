**Namespace:** IsoEngine

# class `Collider`
```csharp
public class Collider
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Collider`
```csharp
public Collider(Entity parent, Vec2 pos, int w, int h, bool trigger = false, bool relativePos = true)
```

Parameter|Description
---|---
Entity **`parent`**
Vec2 **`pos`**
int **`w`**
int **`h`**
bool **`trigger`** = `false`
bool **`relativePos`** = `true`

### public `Collider`
```csharp
public Collider(Entity parent, float x, float y, int w, int h, bool trigger = false, bool relativePos = true)
```

Parameter|Description
---|---
Entity **`parent`**
float **`x`**
float **`y`**
int **`w`**
int **`h`**
bool **`trigger`** = `false`
bool **`relativePos`** = `true`

### public `Collider`
```csharp
public Collider(Entity parent, bool trigger = false, bool relativePos = true)
```

Parameter|Description
---|---
Entity **`parent`**
bool **`trigger`** = `false`
bool **`relativePos`** = `true`

## Methods
### void `Update`
```csharp
public void Update()
```

### void `ApplyOffset`
```csharp
void ApplyOffset()
```

