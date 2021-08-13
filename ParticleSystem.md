**Namespace:** IsoEngine

# class `ParticleSystem`
```csharp
public class ParticleSystem : Entity
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `ParticleSystem`
```csharp
public ParticleSystem(Vec2 pos, int particleSpreadRadius, bool autoRemove = true) : base(Renderer.GetPixelSprite(), pos, 0, 0)
```

Parameter|Description
---|---
Vec2 **`pos`**
int **`particleSpreadRadius`**
bool **`autoRemove`** = `true`

## Methods
### Vec2 `GetNewParticlePos`
```csharp
public Vec2 GetNewParticlePos()
```

### void `AddParticle`
```csharp
public void AddParticle(Particle particle)
```

Parameter|Description
---|---
Particle **`particle`**

### void `Update`
```csharp
public override void Update()
```

### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

