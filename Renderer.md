**Namespace:** Verdant

# class `Renderer`
```csharp
public static class Renderer
```

**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ScreenWidth||
|ScreenHeight||
|Scale||
|Cursor||
|ShowCursor||
|SortEntities||
|GraphicsDevice||
|RenderDuration||
## Methods
### Texture2D `GetPixel`
```csharp
public static Texture2D GetPixel()
```


Get a Texture2D containing a single white pixel.


**Returns:** A Texture2D pixel.

### Sprite `GetPixelSprite`
```csharp
public static Sprite GetPixelSprite()
```


Get a Sprite containing a single white pixel.


**Returns:** A Sprite pixel.

### void `Initialize`
```csharp
public static void Initialize(GraphicsDevice graphicsDevice, int screenWidth, int screenHeight, int scale)
```


Initialize the Renderer. Create a Camera, establish a consistent render scale, etc.


Parameter|Description
---|---
GraphicsDevice **`graphicsDevice`** | A GraphicsDevice, used to build the automatic pixel texture.
int **`screenWidth`** | The width of the screen.
int **`screenHeight`** | The height of the screen.
int **`scale`** | The render scale.

### void `Render`
```csharp
public static void Render(SpriteBatch spriteBatch, Scene scene, bool visualizeBodies = false)
```


Render the current frame containing the elements in the provided managers.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
Scene **`scene`**
bool **`visualizeBodies`** = `false` | For debugging. Determine if Entities should be drawn with their colliders visible or not.

### void `DrawLine`
```csharp
public static void DrawLine(SpriteBatch spriteBatch, Camera camera, Vec2 start, Vec2 end, Color color)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Camera **`camera`**
Vec2 **`start`**
Vec2 **`end`**
Color **`color`**

### void `DrawRectangle`
```csharp
public static void DrawRectangle(SpriteBatch spriteBatch, Camera camera, Vec2 topLeft, Vec2 bottomRight, Color color)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Camera **`camera`**
Vec2 **`topLeft`**
Vec2 **`bottomRight`**
Color **`color`**

### Sprite `GenerateCircleSprite`
```csharp
public static Sprite GenerateCircleSprite(int radius, Color color)
```


Generate a (non-filled) circle Sprite with a given radius and color.


**Returns:** A Sprite with the circle raster.

Parameter|Description
---|---
int **`radius`** | The radius of the circle.
Color **`color`** | The color of the circle.

### void `DrawCircleSpritePoint`
```csharp
private static void DrawCircleSpritePoint(int x, int y, int rad, int diam, Color[] colorData, Color color)
```

Parameter|Description
---|---
int **`x`**
int **`y`**
int **`rad`**
int **`diam`**
Color[] **`colorData`**
Color **`color`**

