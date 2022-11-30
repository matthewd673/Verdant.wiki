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
|Camera||
|Scale||
|Cursor||
|ShowCursor||
|SortEntities||
|GraphicsDevice||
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
public static void Render(SpriteBatch spriteBatch, EntityManager entityManager, UIManager uiManager, bool visualizeBodies = false)
```


Render the current frame containing the elements in the provided managers.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
EntityManager **`entityManager`** | The EntityManager to draw from.
UIManager **`uiManager`** | The UIManager to draw from.
bool **`visualizeBodies`** = `false` | For debugging. Determine if Entities should be drawn with their colliders visible or not.

### void `Render`
```csharp
public static void Render(SpriteBatch spriteBatch, Scene scene, bool visualizeBodies = false)
```


Render the current frame containing the elements in the provided scene.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
Scene **`scene`** | The Scene to draw from.
bool **`visualizeBodies`** = `false` | For debugging. Determine if Entities should be drawn with their colliders visible or not.

### void `DrawLine`
```csharp
public static void DrawLine(SpriteBatch spriteBatch, Vec2 start, Vec2 end, Color color)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Vec2 **`start`**
Vec2 **`end`**
Color **`color`**

### Sprite `GenerateCircleSprite`
```csharp
public static Sprite GenerateCircleSprite(float radius, Color color)
```

Parameter|Description
---|---
float **`radius`**
Color **`color`**

