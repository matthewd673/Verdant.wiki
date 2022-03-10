**Namespace:** IsoEngine.Physics

# class `WallEntity`
```csharp
public class WallEntity : Entity
```


An Entity with a Wall body. Doesn't render or move by default.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `WallEntity`
```csharp
public WallEntity(Vec2 start, Vec2 end) : base(null, new Vec2(0, 0), 0, 0)
```


Initialize a new WallEntity.


Parameter|Description
---|---
Vec2 **`start`** | The start position of the Wall.
Vec2 **`end`** | The end position of the Wall.

## Methods
### void `InitializeBody`
```csharp
protected override void InitializeBody()
```

