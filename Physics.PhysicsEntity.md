**Namespace:** Verdant.Physics

# class `PhysicsEntity`
```csharp
public class PhysicsEntity : Entity
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Components||
|Position||
|Mass||
|InvMass||
|Inertia||
|InvInertia||
|Velocity||
|Acceleration||
|Speed||
|Friction||
|AngleSpeed||
|AngleFriction||
|Elasticity||
|Trigger||
|BodyColor||
## Constructors
### public `PhysicsEntity`
```csharp
public PhysicsEntity(RenderObject sprite, Vec2 position, float width, float height, float mass) : base(sprite, position, (int)width, (int)height)
```


Initialize a new PhysicsEntity. By default, it will have a mass but no Components.
In most cases, it is more appropriate to use an extension like a BallEntity or BoxEntity.


Parameter|Description
---|---
RenderObject **`sprite`**
Vec2 **`position`**
float **`width`**
float **`height`**
float **`mass`**

## Methods
### void `Move`
```csharp
public virtual void Move()
```


Perform physics movement for the Body.


### void `DrawBody`
```csharp
public virtual void DrawBody(SpriteBatch spriteBatch)
```


Visualize the Components of the Body according to the BodyColor.
The default implementation is only intended for debug purposes as
some draw calls, particularly for Circles are highly inefficient.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.

