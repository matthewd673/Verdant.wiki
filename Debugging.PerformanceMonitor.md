**Namespace:** Verdant.Debugging

# class `PerformanceMonitor`
```csharp
public static class PerformanceMonitor
```


Visualize the computation time of each frame.


**Navigate**
- [Properties](#properties)
- [Structs](#structs)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Show|Determines if PerformanceMonitor should be rendered. Data will still be collected while it is hidden.|
|UpdateDuration||
|RenderDuration||
|UIDuration||
|Total||
## Structs
### struct `Metrics`
```csharp
private struct Metrics
```

#### public `Metrics`
```csharp
public Metrics(float updateDuration, float renderDuration, float uiDuration)
```

Parameter|Description
---|---
float **`updateDuration`**
float **`renderDuration`**
float **`uiDuration`**

## Constructors
## Methods
### void `Draw`
```csharp
public static void Draw(Scene scene, SpriteBatch spriteBatch)
```


Draw the PerformanceMonitor.


Parameter|Description
---|---
Scene **`scene`** | The current Scene.
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.

### int `DrawOnStack`
```csharp
private static int DrawOnStack(SpriteBatch spriteBatch, float value, Color color, Vec2Int position, int stackHeight, int histIndex)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
float **`value`**
Color **`color`**
Vec2Int **`position`**
int **`stackHeight`**
int **`histIndex`**

