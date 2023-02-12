**Namespace:** Verdant

# class `RenderObject`
```csharp
public abstract class RenderObject
```


An object that determines what Texture2D should be rendered.


**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Texture|Get the uncropped Texture2D associated with this RenderObject.|
|Width|The draw width of the RenderObject.|
|Height|The draw height of the RenderObject.|
## Methods
### void `Draw`
```csharp
public abstract void Draw(SpriteBatch spriteBatch, Rectangle bounds)
```


Draw the RenderObject.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.
Rectangle **`bounds`** | The screen-space bounds to draw to.

### void `Draw`
```csharp
public abstract void Draw(SpriteBatch spriteBatch, Rectangle bounds, float angle, Vector2 origin)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Rectangle **`bounds`**
float **`angle`**
Vector2 **`origin`**

### void `DrawIndex`
```csharp
public abstract void DrawIndex(SpriteBatch spriteBatch, Rectangle bounds, int x, int y = 0)
```


Draw a cropped portion of the RenderObject.
Some RenderObjects do not index their texture and only support Draw().
Some RenderObjects only use X coordinates to index their texture.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.
Rectangle **`bounds`** | The screen-space bounds to draw to.
int **`x`** | The X coordinate of the cropped sprite.
int **`y`** = `0` | The Y coordinate of the cropped sprite.

### void `DrawIndex`
```csharp
public abstract void DrawIndex(SpriteBatch spriteBatch, Rectangle bounds, float angle, Vector2 origin, int x, int y = 0)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Rectangle **`bounds`**
float **`angle`**
Vector2 **`origin`**
int **`x`**
int **`y`** = `0`

