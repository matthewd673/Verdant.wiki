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
|Manager||
|Position||
|Width||
|Height||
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

