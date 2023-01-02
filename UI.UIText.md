**Namespace:** Verdant.UI

# class `UIText`
```csharp
public class UIText : UIElement
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Text|The string displayed by the UIText.|
|Font|The font used to draw the UIText.|
|Color|The color of the text.|
|BackgroundColor||
|Width|The width of the current string rendered with the current SpriteFont.|
|Height|The height (line spacing) of the current SpriteFont. Changing the string has no effect.|
## Constructors
### public `UIText`
```csharp
public UIText(Vec2 pos, SpriteFont font, string text = "") : base(pos)
```


Initialize a new UIText.


Parameter|Description
---|---
Vec2 **`pos`** | The position of the text.
SpriteFont **`font`** | The SpriteFont to draw the text with.
string **`text`** = `""` | The string to display.

## Methods
### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

