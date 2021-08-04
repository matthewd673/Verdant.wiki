**Namespace:** IsoEngine

# class `Entity`
```csharp
public class Entity
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Entity`
```csharp
public Entity(Texture2D sprite, Vec2 pos, int w, int h)
```

Parameter|Description
---|---
Texture2D **`sprite`**
Vec2 **`pos`**
int **`w`**
int **`h`**

## Methods
### void `SetFriction`
```csharp
public void SetFriction(float friction)
```

Parameter|Description
---|---
float **`friction`**

### void `SetVelocity`
```csharp
public void SetVelocity(Vec2 velocity)
```

Parameter|Description
---|---
Vec2 **`velocity`**

### Vec2 `GetVelocity`
```csharp
public Vec2 GetVelocity()
```

### void `SetAcceleration`
```csharp
public void SetAcceleration(Vec2 acceleration)
```

Parameter|Description
---|---
Vec2 **`acceleration`**

### Vec2 `GetAcceleration`
```csharp
public Vec2 GetAcceleration()
```

### void `SetManager`
```csharp
public void SetManager(EntityManager manager)
```

Parameter|Description
---|---
EntityManager **`manager`**

### void `MarkForRemoval`
```csharp
public void MarkForRemoval()
```

### bool `IsForRemoval`
```csharp
public bool IsForRemoval()
```

### void `AddSimpleCollider`
```csharp
public void AddSimpleCollider(bool trigger = false)
```


Create a Collider encompassing the Entity's bounding box.


Parameter|Description
---|---
bool **`trigger`** = `false` | Determines if the Collider is a trigger or not.

### void `AddCollider`
```csharp
public void AddCollider(Collider c)
```

Parameter|Description
---|---
Collider **`c`**

### void `RemoveCollider`
```csharp
public void RemoveCollider(Collider c)
```

Parameter|Description
---|---
Collider **`c`**

### void `ClearColliders`
```csharp
public void ClearColliders()
```

### List<Collider> `GetColliders`
```csharp
public List<Collider> GetColliders()
```

### void `Update`
```csharp
public virtual void Update()
```

### void `Move`
```csharp
public void Move(float xDelta, float yDelta, Collider moveCollider = null, int discreteSteps = 4, bool moveThroughIfColliding = false)
```


Move the Entity with the given deltas until it hits a solid Collider. NOTE: The Entity must have at least one Collider (solid or trigger).


Parameter|Description
---|---
float **`xDelta`** | The distance to move on the x axis.
float **`yDelta`** | The distance to move on the y axis.
Collider **`moveCollider`** = `null` | The specific Collider to check against. Otherwise, the first Collider added will be used (whether it is a trigger or solid).
int **`discreteSteps`** = `4` | The number of discrete steps to take when checking collisions. Increase for fast objects.
bool **`moveThroughIfColliding`** = `false` | If the Entity is already colliding with another Entity when it begins to move, allow the Entity to pass through it.

### void `Draw`
```csharp
public virtual void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

### void `DrawColliders`
```csharp
public void DrawColliders(SpriteBatch spriteBatch)
```


Draws all of the Colliders attached to the Entity (for debug). Yellow = Solid, Green = Trigger.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch used for drawing.

