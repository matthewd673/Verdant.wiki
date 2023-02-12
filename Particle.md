**Namespace:** Verdant

# class `Particle`
```csharp
public class Particle
```


A Particle to be simulated within a ParticleSystem. Essentially a simplified Entity.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|LifeTimer||
|System||
|Sprite||
|Position||
|Width||
|Height||
|HalfWidth||
|HalfHeight||
|Velocity||
|Acceleration||
|Friction||
|Angle||
|TransformAnimation||
|Dead||
## Constructors
### public `Particle`
```csharp
public Particle(RenderObject sprite, int width = -1, int height = -1)
```


Initialize a new Particle.


Parameter|Description
---|---
RenderObject **`sprite`** | The Particle's sprite.
int **`width`** = `-1` | The width of the Particle.
int **`height`** = `-1` | The height of the Particle.

## Methods
### void `Update`
```csharp
public void Update()
```


Update the Particle.


### void `Draw`
```csharp
public void Draw(SpriteBatch spriteBatch)
```


Draw the Particle.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.

