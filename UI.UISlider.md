**Namespace:** Verdant.UI

# class `UISlider`
```csharp
public class UISlider : UIElement
```


A UIElement that accepts numeric input within a given range.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Hovered|Indicates if the mouse is hovering on the slider's indicator.|
|Grabbed|Indicates if the mouse is grabbing the slider's indicator.|
|IndicatorPosition|The position of the indicator relative to the slider bar.|
|MinValue|The minimum value represented by the slider.|
|MaxValue|The maximum value represented by the slider.|
|Value|The current value of the slider. Setting this value will update the position of the indicator accordingly.|
|IndicatorDrawOffsetX|The visual offset of the indicator from its true position on the bar.|
|IndicatorDrawOffsetY|The visual offset of the indicator from the center of the bar.|
|IndicatorSprite|The RenderObject to use when drawing the indicator.|
|BarSprite|The RenderObject to use when drawing the bar.|
## Constructors
### public `UISlider`
```csharp
public UISlider(Vec2 position, float minValue, float maxValue, RenderObject indicatorSprite, RenderObject barSprite, int barWidth) : base(position, Math.Max(barWidth, indicatorSprite.Width), Math.Max(barSprite.Height, indicatorSprite.Height))
```


Initialize a new UISlider.


Parameter|Description
---|---
Vec2 **`position`** | The position of the slider (top-left of slider bar).
float **`minValue`** | The minimum value of the slider.
float **`maxValue`** | The maximum value of the slider.
RenderObject **`indicatorSprite`** | The RenderObject to use when drawing the slider indicator.
RenderObject **`barSprite`** | The RenderObject to use when drawing the slider bar. The RenderObject will be stretched horizontally to match the bar's width.
int **`barWidth`** | The visual width of the slider bar.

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

### void `OnGrab`
```csharp
protected virtual void OnGrab()
```

### void `OnDrop`
```csharp
protected virtual void OnDrop()
```

### void `OnChanged`
```csharp
protected virtual void OnChanged()
```

### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

