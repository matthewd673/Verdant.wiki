**Namespace:** Verdant.Physics

# class `Body`
```csharp
public class Body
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
|BodyParent||
|BodyColor||
## Constructors
### public `Body`
```csharp
public Body()
```


Initialize a new Body.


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


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.

