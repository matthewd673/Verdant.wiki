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
|Width|The width of the sprite.|
|Height|The height of the sprite.|
|Sprite|The RenderObject to draw.|
|SpriteIndex|The index of the RenderObject to draw (only use if it is an Animation or SpriteSheet).|
## Constructors
### public `UISprite`
```csharp
public UISprite(RenderObject sprite, Vec2 pos) : base(pos)
```


Initialize a new UISprite.


Parameter|Description
---|---
RenderObject **`sprite`** | The sprite to draw.
Vec2 **`pos`** | The position of the sprite on the UI.

### public `UISprite`
```csharp
public UISprite(RenderObject sprite, Vec2 pos, int w, int h) : base(pos)
```


Initialize a new UISprite.


Parameter|Description
---|---
RenderObject **`sprite`** | The sprite to draw.
Vec2 **`pos`** | The position of the sprite on the UI.
int **`w`** | The width of the sprite.
int **`h`** | The height of the sprite.

## Methods
### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

