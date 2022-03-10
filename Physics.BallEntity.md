**Namespace:** IsoEngine.Physics

# class `BallEntity`
```csharp
public class BallEntity : Entity
```


An Entity with a Ball body.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `BallEntity`
```csharp
public BallEntity(RenderObject sprite, Vec2 position, float radius, float mass) : base(sprite, position, (int)(radius * 2), (int)(radius * 2))
```


Initialize a new BallEntity.


Parameter|Description
---|---
RenderObject **`sprite`** | The Entity's sprite.
Vec2 **`position`** | The position of the center of the Entity.
float **`radius`** | The radius of the Entity's Ball. Also used to determine rendering width and height.
float **`mass`** | The mass of the Entity's Body. 0 = infinite mass.

## Methods
### void `InitializeBody`
```csharp
protected override void InitializeBody()
```

### void `SimpleInput`
```csharp
public void SimpleInput()
```


Move according to WASD input. A basic template.


### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

