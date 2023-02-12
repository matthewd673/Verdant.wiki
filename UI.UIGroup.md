**Namespace:** Verdant.UI

# class `UIGroup`
```csharp
public class UIGroup : UIElement
```


A collection of UIElements.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ChildCount||
## Constructors
### public `UIGroup`
```csharp
public UIGroup(Vec2 position) : base(position, 0, 0)
```

Parameter|Description
---|---
Vec2 **`position`**

## Methods
### void `AddElement`
```csharp
public virtual void AddElement(UIElement element)
```

Parameter|Description
---|---
UIElement **`element`**

### void `AddElementRange`
```csharp
public void AddElementRange(List<UIElement> elements)
```

Parameter|Description
---|---
List<UIElement> **`elements`**

### void `RemoveElement`
```csharp
public virtual void RemoveElement(UIElement element)
```

Parameter|Description
---|---
UIElement **`element`**

### void `ApplyQueues`
```csharp
private void ApplyQueues()
```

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

### void `DrawBounds`
```csharp
public override void DrawBounds(SpriteBatch spriteBatch)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**

