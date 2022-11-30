**Namespace:** Verdant.Physics

# class `IKSegment`
```csharp
public class IKSegment : Entity
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Head||
|Tail||
|Angle||
|Length||
## Constructors
### public `IKSegment`
```csharp
public IKSegment(Vec2 pos, float angle, float length) : base(null, pos)
```

Parameter|Description
---|---
Vec2 **`pos`**
float **`angle`**
float **`length`**

### public `IKSegment`
```csharp
public IKSegment(IKSegment parent, float angle, float length) : base(null, parent.Tail)
```

Parameter|Description
---|---
IKSegment **`parent`**
float **`angle`**
float **`length`**

## Methods
### void `CalculateTail`
```csharp
private void CalculateTail()
```

### void `Follow`
```csharp
public void Follow(Vec2 target)
```

Parameter|Description
---|---
Vec2 **`target`**

### void `Update`
```csharp
public override void Update()
```

