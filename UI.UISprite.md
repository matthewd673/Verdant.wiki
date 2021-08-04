**Namespace:** IsoEngine.UI

# class `UISprite`
```csharp
public class UISprite : UIElement
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `UISprite`
```csharp
public UISprite(Texture2D sprite, Vec2 pos) : base(pos, sprite.Width, sprite.Height)
```

Parameter|Description
---|---
Texture2D **`sprite`**
Vec2 **`pos`**

### public `UISprite`
```csharp
public UISprite(Texture2D sprite, Vec2 pos, int w, int h) : base(pos, w, h)
```

Parameter|Description
---|---
Texture2D **`sprite`**
Vec2 **`pos`**
int **`w`**
int **`h`**

### public `UISprite`
```csharp
public UISprite(SpriteSheet sheet, Vec2 pos) : base(pos, sheet.Get(0).Width, sheet.Get(0).Height)
```

Parameter|Description
---|---
SpriteSheet **`sheet`**
Vec2 **`pos`**

### public `UISprite`
```csharp
public UISprite(SpriteSheet sheet, Vec2 pos, int w, int h) : base(pos, w, h)
```

Parameter|Description
---|---
SpriteSheet **`sheet`**
Vec2 **`pos`**
int **`w`**
int **`h`**

## Methods
### void `SetSpriteX`
```csharp
public void SetSpriteX(int x)
```

Parameter|Description
---|---
int **`x`**

### void `SetSpriteCoords`
```csharp
public void SetSpriteCoords(int x, int y)
```

Parameter|Description
---|---
int **`x`**
int **`y`**

### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

