**Namespace:** Verdant.UI

# class `UIElement`
```csharp
public class UIElement
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Manager|The UIManager managing the element.|
|Position|The position of the UIElement in screen space.|
|ForRemoval|Determines if the UIElement will be removed at the end of the update loop.|
## Constructors
### public `UIElement`
```csharp
public UIElement(Vec2 pos)
```


Initialize a new UIElement.


Parameter|Description
---|---
Vec2 **`pos`** | The position of the UIElement.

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

