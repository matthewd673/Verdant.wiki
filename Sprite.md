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

### public `Sprite`
```csharp
public Sprite(Texture2D sprite, Rectangle crop)
```


Initialize a new Sprite.


Parameter|Description
---|---
Texture2D **`sprite`** | The Sprite's texture.
Rectangle **`crop`** | The section of the texture to draw.

## Methods
### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch, Rectangle bounds)
```


Draw the Sprite's texture at the given screen bounds.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.
Rectangle **`bounds`** | The screen-space bounds to draw to.

### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch, Rectangle bounds, float angle, Vector2 origin)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Rectangle **`bounds`**
float **`angle`**
Vector2 **`origin`**

### void `DrawIndex`
```csharp
public override void DrawIndex(SpriteBatch spriteBatch, Rectangle bounds, int x, int y = 0)
```


Sprites do not support DrawIndex, it will be a normal Draw call.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Rectangle **`bounds`**
int **`x`**
int **`y`** = `0`

### void `DrawIndex`
```csharp
public override void DrawIndex(SpriteBatch spriteBatch, Rectangle bounds, float angle, Vector2 origin, int x, int y = 0)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Rectangle **`bounds`**
float **`angle`**
Vector2 **`origin`**
int **`x`**
int **`y`** = `0`

