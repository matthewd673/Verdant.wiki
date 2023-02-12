**Namespace:** Verdant.UI

# class `UILabel`
```csharp
public class UILabel : UIElement
```


A UIElement that displays text.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Text|The string displayed by the UILabel.|
|Font|The font used to draw the UILabel.|
|Color|The color of the text.|
|BackgroundColor|The color of the box behind the text.|
## Constructors
### public `UILabel`
```csharp
public UILabel(Vec2 position, SpriteFont font, string text = "") : base(position, font.MeasureString(text).X, font.MeasureString(text).Y)
```


Initialize a new UILabel.


Parameter|Description
---|---
Vec2 **`position`** | The position of the text.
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

### void `DrawBounds`
```csharp
public override void DrawBounds(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

