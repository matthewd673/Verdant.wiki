**Namespace:** Verdant.Networking

# class `NetworkEntity`
```csharp
[ Serializable ] public class NetworkEntity : Entity
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Manager||
|NetId||
|Managed||
|NetworkEntityType||
|NetworkUpdateFrequency||
## Constructors
### public `NetworkEntity`
```csharp
public NetworkEntity(RenderObject sprite, Vec2 position, int width = -1, int height = -1) : base(sprite, position, width, height)
```

Parameter|Description
---|---
RenderObject **`sprite`**
Vec2 **`position`**
int **`width`** = `-1`
int **`height`** = `-1`

### public `NetworkEntity`
```csharp
public NetworkEntity[JsonConstructor](string netId, int networkEntityType, Vec2 position, int width = -1, int height = -1) : base(null, position, width, height)
```

Parameter|Description
---|---
string **`netId`**
int **`networkEntityType`**
Vec2 **`position`**
int **`width`** = `-1`
int **`height`** = `-1`

## Methods
### byte[] `CombineByteArrays`
```csharp
protected static byte[] CombineByteArrays(params byte[][] arrays)
```

Parameter|Description
---|---
byte[][] **`arrays`**

### void `Update`
```csharp
public override void Update()
```

### void `UnmanagedUpdate`
```csharp
public virtual void UnmanagedUpdate()
```

