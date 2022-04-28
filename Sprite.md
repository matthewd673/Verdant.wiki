**Namespace:** Verdant

# class `Sprite`
```csharp
public class Sprite : RenderObject
```


Sprite is a wrapper class for Texture2D which can be used anywhere a RenderObject is required. Texture2Ds can be implicitly converted to Sprites.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Sprite`
```csharp
public Sprite(Texture2D sprite)
```


Initialize a new Sprite.


Parameter|Description
---|---
Texture2D **`sprite`** | The Sprite's texture.

## Methods
### Texture2D `Draw`
```csharp
public override Texture2D Draw()
```

### Texture2D `DrawIndex`
```csharp
public override Texture2D DrawIndex(int i, int j = 0)
```

Parameter|Description
---|---
int **`i`**
int **`j`** = `0`

