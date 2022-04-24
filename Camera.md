**Namespace:** Verdant

# class `Camera`
```csharp
public class Camera
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Position||
|Width||
|Height||
## Constructors
### public `Camera`
```csharp
public Camera(int w, int h)
```


Initialize a new Camera.


Parameter|Description
---|---
int **`w`** | The width of the screen.
int **`h`** | The height of the screen.

### public `Camera`
```csharp
public Camera(Vec2 pos, int w, int h)
```


Initialize a new Camera.


Parameter|Description
---|---
Vec2 **`pos`** | The initial position of the Camera.
int **`w`** | The width of the screen.
int **`h`** | The height of the screen.

## Methods
### void `Update`
```csharp
public void Update()
```


Update the Camera, performing any animated effects (such as screen shake).


### void `CenterOnEntity`
```csharp
public void CenterOnEntity(Entity e)
```


Position the Camera so that the given Entity is in the center of the frame.


Parameter|Description
---|---
Entity **`e`** | The Entity to center on.

### Vec2 `ScreenToWorldPos`
```csharp
public Vec2 ScreenToWorldPos(float x, float y)
```


Given a position on the screen, return the corresponding position in the world.


**Returns:** A Vec2 representing the position in the world.

Parameter|Description
---|---
float **`x`** | The x coordinate.
float **`y`** | The y coordinate.

### Vec2 `ScreenToWorldPos`
```csharp
public Vec2 ScreenToWorldPos(Vec2 screenPos)
```


Given a position on the screen, return the corresponding position in the world.


**Returns:** A Vec2 representing the position in the world.

Parameter|Description
---|---
Vec2 **`screenPos`** | The position on the screen.

### Vec2 `WorldToScreenPos`
```csharp
public Vec2 WorldToScreenPos(float x, float y)
```


Given a position in the world, return the corresponding position on the screen.


**Returns:** A Vec2 representing the position in the world.

Parameter|Description
---|---
float **`x`** | The x coordinate.
float **`y`** | The y coordinate.

### Vec2 `WorldToScreenPos`
```csharp
public Vec2 WorldToScreenPos(Vec2 worldPos)
```


Given a position in the world, return the corresponding position on the screen.


**Returns:** A Vec2 representing the position in the world.

Parameter|Description
---|---
Vec2 **`worldPos`** | The position in the world.

### Rectangle `GetRenderBounds`
```csharp
public Rectangle GetRenderBounds(float x, float y, int w, int h)
```


Given rectangular dimensions, calculate the Rectangle bounds to render at through the Camera.


**Returns:** A Rectangle representing the proper rendering bounds for the given coordinates.

Parameter|Description
---|---
float **`x`** | The x coordinate.
float **`y`** | The y coordinate.
int **`w`** | The width.
int **`h`** | The height.

### Rectangle `GetRenderBounds`
```csharp
public Rectangle GetRenderBounds(Vec2 pos, int w, int h)
```


Given rectangular dimensions, calculate the Rectangle bounds to render at through the Camera.


**Returns:** A Rectangle representing the proper rendering bounds for the given coordinates.

Parameter|Description
---|---
Vec2 **`pos`** | The position.
int **`w`** | The width.
int **`h`** | The height.

### Rectangle `GetRenderBounds`
```csharp
public Rectangle GetRenderBounds(Entity e)
```


Given an Entity, calculate the Rectangle bounds to render at through the Camera.


**Returns:** A Rectangle representing the proper rendering bounds for the given Entity. The Entity's rotation will not be considered.

Parameter|Description
---|---
Entity **`e`** | The Entity.

### Rectangle `GetRenderBounds`
```csharp
public Rectangle GetRenderBounds(TransformState transformState)
```


Given a TransformState, calculate the Rectangle bounds to render at through the Camera. The TransformState's rotation will not be considered.


**Returns:** A Rectangle representing the proper rendering bounds for the given TransformState.

Parameter|Description
---|---
TransformState **`transformState`** | The TransformState.

### Vec2Int `GetRenderPos`
```csharp
public Vec2Int GetRenderPos(float x, float y)
```


Calculate the screen position that the given coordinates should be rendered at. Unlike WorldToScreenPos(), this method accounts for Camera effects such as screen shake.


**Returns:** A Vec2Int representing the screen render position.

Parameter|Description
---|---
float **`x`** | The x coordinate.
float **`y`** | The y coordinate.

### Vec2Int `GetRenderPos`
```csharp
public Vec2Int GetRenderPos(Vec2 pos)
```


Calculate the screen position that the given Vec2 should be rendered at. Unlike WorldToScreenPos(), this method accounts for Camera effects such as screen shake.


**Returns:** A Vec2Int representing the screen render position.

Parameter|Description
---|---
Vec2 **`pos`** | The position.

### Vec2Int `GetRenderPos`
```csharp
public Vec2Int GetRenderPos(Entity e)
```


Given an Entity, calculate the screen position that it should be rendered at through the Camera.


**Returns:** A Vec2Int representing the rendering position for the given Entity.

Parameter|Description
---|---
Entity **`e`** | The Entity.

### void `SetShake`
```csharp
public void SetShake(float strength, int duration)
```


Add a shake effect to the Camera.


Parameter|Description
---|---
float **`strength`** | The strength of the shake.
int **`duration`** | The duration of the shake (number of frames).

### bool `IsShaking`
```csharp
public bool IsShaking()
```


Check if the Camera is currently shaking.


**Returns:** Returns true if the Camera is currently shaking. Otherwise, return false.

### void `ApplyShake`
```csharp
void ApplyShake()
```


Apply the current shake of the Camera.


### Vec2 `GetCameraRenderPos`
```csharp
public Vec2 GetCameraRenderPos()
```


Get the position of the Camera with any offsets (shake effect, etc.) applied.


**Returns:** A Vec2 representing the render position of the Camera.

