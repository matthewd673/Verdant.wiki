**Namespace:** Verdant.UI

# class `UITextBox`
```csharp
public class UITextBox : UIElement
```


A UIElement that accepts text input.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Hovered|Denotes if the UITextBox is hovered.|
|Focused|Denotes if the UITextBox is focused. If the UITextBox is focused, it is accepting input.|
|Text|The string contents of the UITextBox.|
|MaxLength|The maximum number of characters allowed in the text string. Set to a negative number for infinite length.|
|Font|The font used to draw the UITextBox.|
|Color|The color of the text.|
|BackgroundColor|The color of the background box.|
|OutlineColor|The color of the focus outline (if enabled).|
|OutlineThickness|The thickness of the focus outline (if enabled).|
|ShowFocusOutline|Determines if an outline should be drawn when the UITextBox is focused.|
|ShowCaret|Determines if a caret should be drawn when typing.|
|Numeric|Determines if the UITextBox should only accept numeric (int & real) input.|
|CaretPosition|The position of the caret within the string.|
|AbsoluteWidth|The width of the UITextBox (may change when the text changes).|
|MinWidth|The minimum (pixel) width of the UITextBox.|
|AbsoluteHeight|The height of the UITextBox (does not change when the text changes).|
## Constructors
### public `UITextBox`
```csharp
public UITextBox(Vec2 position, SpriteFont font, string text = "") : base(position, 0, font.LineSpacing)
```


Initialize a new UITextBox.


Parameter|Description
---|---
Vec2 **`position`** | The position of the textbox.
SpriteFont **`font`** | The SpriteFont to draw the text with.
string **`text`** = `""` | The string to display by default.

## Methods
### void `Update`
```csharp
public override void Update()
```

### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

### void `OnHover`
```csharp
protected virtual void OnHover()
```

### void `OnHoverExit`
```csharp
protected virtual void OnHoverExit()
```

### void `OnFocus`
```csharp
protected virtual void OnFocus()
```

### void `OnFocusLost`
```csharp
protected virtual void OnFocusLost()
```

### void `OnSubmit`
```csharp
protected virtual void OnSubmit()
```

### void `OnKeyPressed`
```csharp
protected virtual void OnKeyPressed(Keys key)
```

Parameter|Description
---|---
Keys **`key`**

### void `OnChanged`
```csharp
protected virtual void OnChanged()
```

### char `GetKeyChar`
```csharp
private static char GetKeyChar(KeyboardState state, Keys k)
```

Parameter|Description
---|---
KeyboardState **`state`**
Keys **`k`**

### bool `CharIsNumeric`
```csharp
private static bool CharIsNumeric(char c)
```

Parameter|Description
---|---
char **`c`**

---

# class `KeyPressedEventArgs`
```csharp
public class KeyPressedEventArgs : EventArgs
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
## Properties
|Property|Description|
|---|---|
|Key||
## Constructors
### public `KeyPressedEventArgs`
```csharp
public KeyPressedEventArgs(Keys key)
```

Parameter|Description
---|---
Keys **`key`**

