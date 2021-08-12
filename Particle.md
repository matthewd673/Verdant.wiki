**Namespace:** IsoEngine

# class `Particle`
```csharp
public class Particle : Entity
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Particle`
```csharp
public Particle(IRenderObject sprite, Vec2 pos, int w, int h, int lifetime) : base(sprite, pos, w, h)
```


Initialize a new Particle.


Parameter|Description
---|---
IRenderObject **`sprite`** | The Particle's sprite.
Vec2 **`pos`** | The position of the Particle.
int **`w`** | The width of the Particle.
int **`h`** | The height of the Particle.
int **`lifetime`** | The number of frames the Particle should live before being marked as dead.

## Methods
### void `Update`
```csharp
public override void Update()
```

### bool `IsDead`
```csharp
public bool IsDead()
```

