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
public ParticleSystem(Vec2 pos, int spreadRadius, bool autoRemove = true) : base(Renderer.GetPixelSprite(), pos, 0, 0)
```


Initialize a new ParticleSystem.


Parameter|Description
---|---
Vec2 **`pos`** | The position of the system.
int **`spreadRadius`** | The radius that GetNewParticlePos will spawn within.
bool **`autoRemove`** = `true` | Determine if dead particles should be removed automatically.

## Methods
### void `SpawnParticle`
```csharp
public void SpawnParticle(ParticleConfiguration configuration)
```

Parameter|Description
---|---
ParticleConfiguration **`configuration`**

### Vec2 `GetNewParticlePos`
```csharp
public Vec2 GetNewParticlePos()
```


Get a new, random spawn point within the spawn radius. The spawn position is NOT relative to the ParticleSystem's position.


**Returns:** A Vec2 representing a new possible spawn position.

### void `AddParticle`
```csharp
public void AddParticle(Particle particle)
```


Add a Particle to the system.


Parameter|Description
---|---
Particle **`particle`** | The Particle to add.

### void `Update`
```csharp
public override void Update()
```


Update the ParticleSystem, and all child Particles.


### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```


Draw all Particles in the system.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to use when drawing.

