**Namespace:** Verdant.UI

# class `UIButton`
```csharp
public class UIButton : UISprite
```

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
public UIButton(RenderObject sprite, Vec2 pos) : base(sprite, pos)
```


Initialize a new UIButton.


Parameter|Description
---|---
RenderObject **`sprite`** | The sprite to render (also used to determine the button's width and height).
Vec2 **`pos`** | The position of the button.

### public `UIButton`
```csharp
public UIButton(RenderObject sprite, Vec2 pos, int w, int h) : base(sprite, pos, w, h)
```


Initialize a new UIButton.


Parameter|Description
---|---
RenderObject **`sprite`** | The sprite to render.
Vec2 **`pos`** | The position of the button.
int **`w`** | The width of the button.
int **`h`** | The height of the button.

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

