**Namespace:** IsoEngine.Physics

# class `BoxEntity`
```csharp
public class BoxEntity : Entity
```


An Entity with a Box body.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `BoxEntity`
```csharp
public BoxEntity(RenderObject sprite, Vec2 position, int width, int height, float mass) : base(sprite, position, width, height)
```


Initialize a new BoxEntity.


Parameter|Description
---|---
RenderObject **`sprite`** | The Entity's sprite.
Vec2 **`position`** | The position of the center of the Entity.
int **`width`** | The width of the Box.
int **`height`** | The height of the Box.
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

