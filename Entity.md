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
public Entity(IRenderObject sprite, Vec2 pos, int w, int h)
```


Initialize a new Entity.


Parameter|Description
---|---
IRenderObject **`sprite`** | The Entity's sprite.
Vec2 **`pos`** | The position of the Entity.
int **`w`** | The width of the Entity.
int **`h`** | The height of the Entity.

## Methods
### void `SetFriction`
```csharp
public void SetFriction(float friction)
```


Set the Entity's current friction.


Parameter|Description
---|---
float **`friction`** | The friction value, typically between 0 and 1.

### void `SetVelocity`
```csharp
public void SetVelocity(Vec2 velocity)
```


Set the Entity's current velocity.


Parameter|Description
---|---
Vec2 **`velocity`** | The velocity value, represented as a Vec2.

### Vec2 `GetVelocity`
```csharp
public Vec2 GetVelocity()
```


Get the Entity's current velocity.


**Returns:** The current velocity, represented as a Vec2.

### void `SetAcceleration`
```csharp
public void SetAcceleration(Vec2 acceleration)
```


Set the Entity's current acceleration.


Parameter|Description
---|---
Vec2 **`acceleration`** | The acceleration value, represented as a Vec2.

### Vec2 `GetAcceleration`
```csharp
public Vec2 GetAcceleration()
```


Get the Entity's current acceleration.


**Returns:** The current acceleration, represented as a Vec2.

### void `SetManager`
```csharp
public void SetManager(EntityManager manager)
```


Manually set the Entity's parent EntityManager. This is performed automatically when adding an Entity to an EntityManager.


Parameter|Description
---|---
EntityManager **`manager`** | The EntityManager to mark as parent.

### void `MarkForRemoval`
```csharp
public void MarkForRemoval()
```


Mark this Entity to be removed from the EntityManager at the end of the update loop.


### bool `IsForRemoval`
```csharp
public bool IsForRemoval()
```


Check if this Entity is marked for removal from the EntityManager.


**Returns:** Returns true if the Entity is marked for removal.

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


Add a Collider to the Entity.


Parameter|Description
---|---
Collider **`c`** | The Collider to add.

### void `RemoveCollider`
```csharp
public void RemoveCollider(Collider c)
```


Remove a Collider from the Entity.


Parameter|Description
---|---
Collider **`c`** | The Collider to remove.

### void `ClearColliders`
```csharp
public void ClearColliders()
```


Remove all Colliders from the Entity.


### List<Collider> `GetColliders`
```csharp
public List<Collider> GetColliders()
```


Get a list of all the Colliders currently attached to the Entity.


**Returns:** A list of all Colliders on the Entity.

### void `Update`
```csharp
public virtual void Update()
```


Perform the Entity's basic update loop: performing physics movement, updating child Colliders, and updating the z-index if appropriate.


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


Perfom a basic render of the Entity.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.

### void `DrawColliders`
```csharp
public void DrawColliders(SpriteBatch spriteBatch)
```


Draws all of the Colliders attached to the Entity (for debug). Yellow = Solid, Green = Trigger.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.

