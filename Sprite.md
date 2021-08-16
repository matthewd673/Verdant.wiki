**Namespace:** IsoEngine

# class `Sprite`
```csharp
public class Sprite : RenderObject
```


Sprite is a wrapper class for Texture2D which can be used anywhere an IRenderObject is required. Texture2Ds can be implicitly converted to Sprites.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Sprite`
```csharp
public Sprite(Texture2D sprite)
```

Parameter|Description
---|---
Texture2D **`sprite`**

## Methods
### Texture2D `Get`
```csharp
public override Texture2D Get()
```

### Texture2D `GetIndex`
```csharp
public override Texture2D GetIndex(int i, int j = 0)
```

Parameter|Description
---|---
int **`i`**
int **`j`** = `0`

