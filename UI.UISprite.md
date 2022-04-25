**Namespace:** Verdant.UI

# class `UISprite`
```csharp
public class UISprite : UIElement
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Width||
|Height||
## Constructors
### public `UISprite`
```csharp
public UISprite(Sprite sprite, Vec2 pos) : base(pos)
```

Parameter|Description
---|---
Sprite **`sprite`**
Vec2 **`pos`**

### public `UISprite`
```csharp
public UISprite(Sprite sprite, Vec2 pos, int w, int h) : base(pos)
```

Parameter|Description
---|---
Sprite **`sprite`**
Vec2 **`pos`**
int **`w`**
int **`h`**

### public `UISprite`
```csharp
public UISprite(SpriteSheet sheet, Vec2 pos) : base(pos)
```

Parameter|Description
---|---
SpriteSheet **`sheet`**
Vec2 **`pos`**

### public `UISprite`
```csharp
public UISprite(SpriteSheet sheet, Vec2 pos, int w, int h) : base(pos)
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

