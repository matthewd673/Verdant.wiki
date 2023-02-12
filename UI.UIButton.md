**Namespace:** Verdant.UI

# class `UIButton`
```csharp
public class UIButton : UISprite
```


A UIElement that accepts mouse click input.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Hovered|Denotes if the UIButton is hovered.|
## Constructors
### public `UIButton`
```csharp
public UIButton(RenderObject sprite, Vec2 position) : base(sprite, position)
```


Initialize a new UIButton.


Parameter|Description
---|---
RenderObject **`sprite`** | The sprite to render (also used to determine the button's width and height).
Vec2 **`position`** | The position of the button.

### public `UIButton`
```csharp
public UIButton(RenderObject sprite, Vec2 position, int width, int height) : base(sprite, position, width, height)
```


Initialize a new UIButton.


Parameter|Description
---|---
RenderObject **`sprite`** | The sprite to render.
Vec2 **`position`** | The position of the button.
int **`width`** | The width of the button.
int **`height`** | The height of the button.

## Methods
### void `Update`
```csharp
public override void Update()
```

### void `OnHover`
```csharp
protected virtual void OnHover()
```

### void `OnHoverExit`
```csharp
protected virtual void OnHoverExit()
```

### void `OnClick`
```csharp
protected virtual void OnClick()
```

