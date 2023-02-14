**Namespace:** Verdant

# class `Camera`
```csharp
public class Camera : Entity
```


Used by the Renderer to render Entities in world space to the screen.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Camera`
```csharp
public Camera(int width, int height) : base(RenderObject.None, new Vec2(), width, height)
```


Initialize a new Camera.


Parameter|Description
---|---
int **`width`** | The width of the screen.
int **`height`** | The height of the screen.

### public `Camera`
```csharp
public Camera(Vec2 position, int width, int height) : base(RenderObject.None, position, width, height)
```


Initialize a new Camera.


Parameter|Description
---|---
Vec2 **`position`** | The initial position of the Camera.
int **`width`** | The width of the screen.
int **`height`** | The height of the screen.

## Methods
### void `Update`
```csharp
public override void Update()
```


Update the Camera, performing any animated effects (such as screen shake).


### void `CenterOnPoint`
```csharp
public void CenterOnPoint(Vec2 point)
```


Position the Camera so that the given world point is in the center of the view.


Parameter|Description
---|---
Vec2 **`point`** | The point to center on.

### Vec2 `ScreenToWorldPos`
```csharp
public Vec2 ScreenToWorldPos(int x, int y)
```


Given a position on the screen, return the corresponding position in the world.


**Returns:** A Vec2 representing the position in the world.

Parameter|Description
---|---
int **`x`** | The x coordinate.
int **`y`** | The y coordinate.

### Vec2 `ScreenToWorldPos`
```csharp
public Vec2 ScreenToWorldPos(Vec2Int screenPos)
```


Given a position on the screen, return the corresponding position in the world.


**Returns:** A Vec2 representing the position in the world.

Parameter|Description
---|---
Vec2Int **`screenPos`** | The position on the screen.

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
public Rectangle GetRenderBounds(float x, float y, float width, float height)
```


Given rectangular dimensions in world-space, return the rectangle's on-screen bounds.


**Returns:** A Rectangle representing the proper rendering bounds for the given coordinates.

Parameter|Description
---|---
float **`x`** | The x coordinate.
float **`y`** | The y coordinate.
float **`width`** | The width.
float **`height`** | The height.

### Rectangle `GetRenderBounds`
```csharp
public Rectangle GetRenderBounds(Vec2 pos, float width, float height)
```


Given rectangular dimensions, calculate the Rectangle bounds to render at through the Camera.


**Returns:** A Rectangle representing the proper rendering bounds for the given coordinates.

Parameter|Description
---|---
Vec2 **`pos`** | The position.
float **`width`** | The width.
float **`height`** | The height.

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

