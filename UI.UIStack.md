**Namespace:** Verdant.UI

# class `UIStack`
```csharp
public class UIStack : UIGroup
```


A UIGroup that automatically arranges its children in a stack.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Vertical|Determines if the UIStack is aligned vertically or horizontally|
|Gap|The minimum padding between all elements in the stack.|
|Position||
## Constructors
### public `UIStack`
```csharp
public UIStack(Vec2 position, bool vertical = true) : base(position)
```


Initialize a new UIStack.


Parameter|Description
---|---
Vec2 **`position`** | The position of the UIStack (and its first element).
bool **`vertical`** = `true` | Determines if the UIStack is aligned vertically or horizontally.

## Methods
### void `AddElement`
```csharp
public override void AddElement(UIElement element)
```


Add an element onto the UIStack.
The element will be repositioned but will otherwise remain unchanged.


Parameter|Description
---|---
UIElement **`element`** | The element to add to the stack.

### void `AddPadding`
```csharp
public void AddPadding(float padding)
```

Parameter|Description
---|---
float **`padding`**

