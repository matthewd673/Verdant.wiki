**Namespace:** IsoEngine.UI

# class `UIButton`
```csharp
public class UIButton : UISprite
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `UIButton`
```csharp
public UIButton(Texture2D sprite, Vec2 pos) : base(sprite, pos)
```

Parameter|Description
---|---
Texture2D **`sprite`**
Vec2 **`pos`**

### public `UIButton`
```csharp
public UIButton(Texture2D sprite, Vec2 pos, int w, int h) : base(sprite, pos, w, h)
```

Parameter|Description
---|---
Texture2D **`sprite`**
Vec2 **`pos`**
int **`w`**
int **`h`**

### public `UIButton`
```csharp
public UIButton(SpriteSheet sheet, Vec2 pos) : base(sheet, pos)
```

Parameter|Description
---|---
SpriteSheet **`sheet`**
Vec2 **`pos`**

### public `UIButton`
```csharp
public UIButton(SpriteSheet sheet, Vec2 pos, int w, int h) : base(sheet, pos, w, h)
```

Parameter|Description
---|---
SpriteSheet **`sheet`**
Vec2 **`pos`**
int **`w`**
int **`h`**

## Methods
### void `Update`
```csharp
public override void Update()
```

### void `OnHover`
```csharp
void OnHover()
```

### void `OnHoverExit`
```csharp
void OnHoverExit()
```

### void `OnClick`
```csharp
void OnClick()
```

### void `SetHoverAction`
```csharp
public void SetHoverAction(Action<UIButton> hoverAction)
```

Parameter|Description
---|---
Action<UIButton> **`hoverAction`**

### void `SetHoverExitAction`
```csharp
public void SetHoverExitAction(Action<UIButton> hoverExitAction)
```

Parameter|Description
---|---
Action<UIButton> **`hoverExitAction`**

### void `SetClickAction`
```csharp
public void SetClickAction(Action<UIButton> clickAction)
```

Parameter|Description
---|---
Action<UIButton> **`clickAction`**

