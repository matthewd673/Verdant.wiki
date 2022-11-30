**Namespace:** Verdant.Physics

# class `CollisionData`
```csharp
internal class CollisionData
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `CollisionData`
```csharp
public CollisionData(PhysicsEntity a, PhysicsEntity b, Vec2 normal, float pen, Vec2 cp)
```


Initialize a new CollisionData.


Parameter|Description
---|---
PhysicsEntity **`a`** | The first colliding Body.
PhysicsEntity **`b`** | The second colliding Body.
Vec2 **`normal`** | The normal of the collision.
float **`pen`** | The penetration depth of the collision.
Vec2 **`cp`** | The contact point of the collision.

## Methods
### void `PenetrationResolution`
```csharp
public void PenetrationResolution()
```


Move the colliding bodies to resolve the penetration of the collision.


### void `CollisionResolution`
```csharp
public void CollisionResolution()
```


Move and rotate the colliding bodies to resolve the collision.


