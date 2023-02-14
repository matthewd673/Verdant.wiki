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
|AbsolutePosition|The top-left position of the UIElement on the screen (where its margin begins).|
|AbsoluteWidth|The width of the UIElement, not including padding or margin.|
|AbsoluteHeight|The height of the UIElement, not including padding or margin.|
|Width|The width of the UIElement in screen space (including padding and margin).|
|Height|The height of the UIElement in screen space (including padding and margin).|
|Margin|The margin surrounding the UIElement.|
|Padding|The padding within the UIElement.|
|InnerPosition||
|InnerWidth||
|InnerHeight||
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


Update the UIElement.


### void `Draw`
```csharp
public virtual void Draw(SpriteBatch spriteBatch)
```


Draw the UIElement.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.

### void `DrawBounds`
```csharp
public virtual void DrawBounds(SpriteBatch spriteBatch)
```


Draw the UIElement box model bounds.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.

### bool `IsType`
```csharp
public bool IsType(Type t)
```


Check if this UIElement is of a given type.


**Returns:** True if the UIElement is of the given type or is a subclass of the given type.

Parameter|Description
---|---
Type **`t`** | The type.

