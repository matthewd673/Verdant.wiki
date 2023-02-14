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
|ChildCount|The number of children currently in the UIGroup.|
|BackgroundColor|The background color of the UIGroup.|
|Alignment|The alignment of the UIGroup. For UIGroups that don't reposition children this will have no effect.|
## Constructors
### public `UIGroup`
```csharp
public UIGroup(Vec2 position) : base(position, 0, 0)
```


Initialize a new UIGroup.


Parameter|Description
---|---
Vec2 **`position`** | The position of the UIGroup.

## Methods
### void `AddElement`
```csharp
public virtual void AddElement(UIElement element)
```


Add an element to the UIGroup.
This UIElement will be managed by the UIGroup's UIManager.


Parameter|Description
---|---
UIElement **`element`** | 

### void `AddElementRange`
```csharp
public void AddElementRange(List<UIElement> elements)
```


Add a set of elements to the UIGroup.
These UIElements will be managed by the UIGroup's UIManager.


Parameter|Description
---|---
List<UIElement> **`elements`** | 

### void `RemoveElement`
```csharp
public virtual void RemoveElement(UIElement element)
```


Remove an element from the UIGroup.


Parameter|Description
---|---
UIElement **`element`** | The element to remove.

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

