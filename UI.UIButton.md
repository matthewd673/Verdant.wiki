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
|Hovered||
## Constructors
### public `UIButton`
```csharp
public UIButton(Sprite sprite, Vec2 pos) : base(sprite, pos)
```

Parameter|Description
---|---
Sprite **`sprite`**
Vec2 **`pos`**

### public `UIButton`
```csharp
public UIButton(Sprite sprite, Vec2 pos, int w, int h) : base(sprite, pos, w, h)
```

Parameter|Description
---|---
Sprite **`sprite`**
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

