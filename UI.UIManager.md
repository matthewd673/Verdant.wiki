**Namespace:** Verdant.UI

# class `UIManager`
```csharp
public class UIManager
```


Manages the creation, deletion, and update logic of UIElements


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Scene|The Scene that this UIManager belongs to.|
|UIElementCount|The number of UIElements currently managed by the UIManager.|
|UpdateDuration|The duration (in milliseconds) of the last Update call.|
|Updating|Indicates if the UIManager has entered the update loop.|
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

### void `ApplyQueues`
```csharp
private void ApplyQueues()
```

### void `Update`
```csharp
public void Update()
```


Update all elements in the manager.


