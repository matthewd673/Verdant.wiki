**Namespace:** Verdant

# class `Particle`
```csharp
public class Particle : PhysicsEntity
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Particle`
```csharp
public Particle(RenderObject sprite, Vec2 pos, int w, int h, int lifetime) : base(sprite, pos, w, h, mass: 0)
```


Initialize a new Particle.


Parameter|Description
---|---
RenderObject **`sprite`** | The Particle's sprite.
Vec2 **`pos`** | The position of the Particle.
int **`w`** | The width of the Particle.
int **`h`** | The height of the Particle.
int **`lifetime`** | The number of frames the Particle should live before being marked as dead.

## Methods
### void `Update`
```csharp
public override void Update()
```


Update the Particle.


### bool `IsDead`
```csharp
public bool IsDead()
```


Check if the Particle is dead.


**Returns:** Returns true if the Particle is dead, false otherwise.

