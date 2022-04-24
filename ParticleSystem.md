**Namespace:** Verdant

# class `ParticleSystem`
```csharp
public class ParticleSystem : Entity
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|SpreadRadius||
|AutoRemove||
|Sprites|particle settings|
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
public void SpawnParticle()
```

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

### float `SelectFloatFromRange`
```csharp
private static float SelectFloatFromRange(float[] range)
```

Parameter|Description
---|---
float[] **`range`**

### int `SelectIntFromRange`
```csharp
private static int SelectIntFromRange(int[] range)
```

Parameter|Description
---|---
int[] **`range`**

