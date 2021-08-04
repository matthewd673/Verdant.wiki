**Namespace:** IsoEngine.UI

# class `UIElement`
```csharp
public class UIElement
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `UIElement`
```csharp
public UIElement(Vec2 pos, int w, int h)
```

Parameter|Description
---|---
Vec2 **`pos`**
int **`w`**
int **`h`**

## Methods
### void `SetManager`
```csharp
public void SetManager(UIManager manager)
```

Parameter|Description
---|---
UIManager **`manager`**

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

### void `MarkForRemoval`
```csharp
public void MarkForRemoval()
```

### bool `IsForRemoval`
```csharp
public bool IsForRemoval()
```

