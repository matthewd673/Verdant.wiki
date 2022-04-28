**Namespace:** Verdant.UI

# class `UIManager`
```csharp
public class UIManager
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `UIManager`
```csharp
public UIManager()
```


Initialize a new UIManager.


## Methods
### void `AddElement`
```csharp
public void AddElement(UIElement e)
```


Add a new UIElement to the manager.


Parameter|Description
---|---
UIElement **`e`** | The element to add.

### void `AddElementRange`
```csharp
public void AddElementRange(List<UIElement> l)
```


Add a collection of UIElements to the manager.


Parameter|Description
---|---
List<UIElement> **`l`** | The List of elements to add.

### void `RemoveElement`
```csharp
public void RemoveElement(UIElement e)
```


Remove a UIElement from the manager.


Parameter|Description
---|---
UIElement **`e`** | The element to remove.

### List<UIElement> `GetElements`
```csharp
public List<UIElement> GetElements()
```


Get all elements managed by this UIManager.


**Returns:** A list of all elements in the manager.

### void `ForceApplyQueues`
```csharp
public void ForceApplyQueues()
```


Force the UIManager to add and remove all queued elements. Use with caution.


### void `Update`
```csharp
public void Update()
```


Update all elements in the manager.


