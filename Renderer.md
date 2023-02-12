**Namespace:** Verdant

# class `Renderer`
```csharp
public static class Renderer
```


Manages the rendering of the current Scene and stores relevant information about the game window's graphics.


**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ScreenWidth|The width of the game window.|
|ScreenHeight|The height of the game window.|
|Scale|The scale at which everything will be rendered.|
|Cursor|A custom cursor Sprite, which will be rendered if ShowCursor is true.|
|ShowCursor|Determines if the custom cursor Sprite should be rendered.|
|SortEntities|Determines if Entities should be sorted according to z-index before rendering.|
|SortUIElements|Determines if UIElements should be sorted according to z-index before rendering.|
|GraphicsDevice|The window's GraphicsDevice.|
|RenderDuration|The duration (in milliseconds) of the last Render call.|
|Pixel||
|PixelSprite||
## Methods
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
public static void Render(SpriteBatch spriteBatch, Scene scene, bool visualizeBodies = false, bool visualizeUIBounds = false)
```


Render the current frame containing the elements in the provided managers.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
Scene **`scene`** | The Scene to render.
bool **`visualizeBodies`** = `false` | For debugging. Determine if Entities should be drawn with their colliders visible.
bool **`visualizeUIBounds`** = `false` | For debugging. Determine if UIElements should be drawn with their bounds visible.

### void `DrawLine`
```csharp
public static void DrawLine(SpriteBatch spriteBatch, Vec2 start, Vec2 end, Color color)
```


Draw a line on the screen in screen space.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
Vec2 **`start`** | The start point of the line.
Vec2 **`end`** | The end point of the line.
Color **`color`** | The color of the line.

### void `DrawLine`
```csharp
public static void DrawLine(SpriteBatch spriteBatch, Camera camera, Vec2 start, Vec2 end, Color color)
```


Draw a line on the screen in world space.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
Camera **`camera`** | The Camera to render through.
Vec2 **`start`** | The start point of the line.
Vec2 **`end`** | The end point of the line.
Color **`color`** | The color of the line.

### void `DrawRectangle`
```csharp
public static void DrawRectangle(SpriteBatch spriteBatch, Camera camera, Vec2 topLeft, Vec2 bottomRight, Color color)
```


Draw an axis-aligned rectangle in world space.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
Camera **`camera`** | The Camera to render through.
Vec2 **`topLeft`** | The coordinates of the top left corner of the Rectangle.
Vec2 **`bottomRight`** | The coordinates of the bottom right corner of the Rectangle.
Color **`color`** | The color of the Rectangle.

### void `DrawRectangle`
```csharp
public static void DrawRectangle(SpriteBatch spriteBatch, Vec2 topLeft, Vec2 bottomRight, Color color)
```


Draw an axis-aligned rectangle in screen space.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
Vec2 **`topLeft`** | The coordinates of the top left corner of the Rectangle.
Vec2 **`bottomRight`** | The coordinates of the bottom right corner of the Rectangle.
Color **`color`** | The color of the Rectangle.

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

