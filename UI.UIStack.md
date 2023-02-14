**Namespace:** Verdant.UI

# class `UIStack`
```csharp
public class UIStack : UIGroup
```


A UIGroup that automatically positions its children in a stack.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Vertical|Indicates if the UIStack is aligned vertically or horizontally|
|Gap|The minimum margin between all elements in the stack.|
|Position||
## Constructors
### public `UIStack`
```csharp
public UIStack(Vec2 position, bool vertical = true) : base(position)
```


Initialize a new UIStack.


Parameter|Description
---|---
Vec2 **`position`** | The position of the UIStack.
bool **`vertical`** = `true` | Determines if the UIStack is aligned vertically or horizontally.

## Methods
### void `AddGap`
```csharp
public void AddGap(float gap)
```


Add an additional gap after the last element in the stack.


Parameter|Description
---|---
float **`gap`** | The size of the gap.

### void `Update`
```csharp
public override void Update()
```

