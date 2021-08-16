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


Initialize a new Collider.


Parameter|Description
---|---
Entity **`parent`** | The parent Entity of the Collider.
Vec2 **`pos`** | The position.
int **`w`** | The width.
int **`h`** | The height.
bool **`trigger`** = `false` | Determines if the Collider will be marked as a trigger.
bool **`relativePos`** = `true` | Determines if the Collider's position will be calculated relative to the parent's position (and updated accordingly).

### public `Collider`
```csharp
public Collider(Entity parent, float x, float y, int w, int h, bool trigger = false, bool relativePos = true)
```


Initialize a new Collider.


Parameter|Description
---|---
Entity **`parent`** | The parent Entity of the Collider.
float **`x`** | The x position.
float **`y`** | The y position.
int **`w`** | The width.
int **`h`** | The height.
bool **`trigger`** = `false` | Determines if the Collider will be marked as a trigger.
bool **`relativePos`** = `true` | Determines if the Collider's position will be calculated relative to the parent's position (and updated accordingly).

### public `Collider`
```csharp
public Collider(Entity parent, bool trigger = false, bool relativePos = true)
```


Initialize a new Collider using the bounds of the given Entity.


Parameter|Description
---|---
Entity **`parent`** | The parent Entity of the Collider.
bool **`trigger`** = `false` | Determines if the Collider will be marked as a trigger.
bool **`relativePos`** = `true` | Determines if the Collider's position will be calculated relative to the parent's position (and updated accordingly).

## Methods
### void `Update`
```csharp
public void Update()
```


Update the Collider (apply relative position).


### void `ApplyOffset`
```csharp
void ApplyOffset()
```


Update the Collider's position according to the parent's position and the offset values.


