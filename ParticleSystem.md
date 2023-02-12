**Namespace:** Verdant

# class `ParticleSystem`
```csharp
public class ParticleSystem : Entity
```


Spawns and simulates a collection of Particles.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|SelfRemove|Determines if the system should remove itself from its EntityManager when every Particle is dead.|
|Radius|The radius that Particles may spawn within.|
|DefaultLifetime||
|DefaultAcceleration||
|DefaultVelocity||
|DefaultFriction||
|DefaultTransformAnimation||
## Constructors
### public `ParticleSystem`
```csharp
public ParticleSystem(Vec2 pos) : base(Renderer.PixelSprite, pos, 0, 0)
```


Initialize a new ParticleSystem.


Parameter|Description
---|---
Vec2 **`pos`** | The position of the system.

## Methods
### void `SpawnParticle`
```csharp
public void SpawnParticle(Particle particle)
```


Spawn a Particle within the system, according to the system's properties.


Parameter|Description
---|---
Particle **`particle`** | The Particle to add.

### Vec2 `GenerateParticlePos`
```csharp
private Vec2 GenerateParticlePos()
```


Get a new, random spawn point within the spawn radius. The spawn position is NOT relative to the ParticleSystem's position.


**Returns:** A Vec2 representing a new possible spawn position.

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

