**Namespace:** Verdant.UI

# class `UIElement`
```csharp
public class UIElement
```


An object within the UI.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Manager|The UIManager managing the element.|
|Parent|The UIGroup that contains the element. Not all UIElements have a parent.|
|Position|The position of the UIElement relative to its parent.|
|AbsolutePosition|The position of the UIElement on the screen.|
|Width|The width of the UIElement in screen space.|
|Height|The height of the UIElement in screen space.|
|ForRemoval|Determines if the UIElement will be removed at the end of the update loop.|
|ZIndex|The z-index, used for sorting.|
|Show|Determines if the UIElement should be rendered.|
## Constructors
### public `UIElement`
```csharp
public UIElement(Vec2 position, float width, float height)
```


Initialize a new UIElement.


Parameter|Description
---|---
Vec2 **`position`** | The position of the UIElement.
float **`width`** | The width of the UIElement.
float **`height`** | The height of the UIElement.

## Methods
### void `Update`
```csharp
public virtual void Update()
```

### void `Draw`
```csharp
public virtual void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

### void `DrawBounds`
```csharp
public virtual void DrawBounds(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

