**Namespace:** IsoEngine.Physics

# class `CapsuleEntity`
```csharp
public class CapsuleEntity : Entity
```


An Entity with a Capsule body.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `CapsuleEntity`
```csharp
public CapsuleEntity(RenderObject sprite, Vec2 position, int radius, int height, float mass) : base(sprite, position, radius * 2, height)
```


Initialize a new CapsuleEntity.


Parameter|Description
---|---
RenderObject **`sprite`** | The Entity's sprite.
Vec2 **`position`** | The position of the center of the Entity.
int **`radius`** | The radius of the Capsule (half the width of the Rectangle component).
int **`height`** | The height of the Rectangle component.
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


### void `Move`
```csharp
public override void Move()
```

### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

