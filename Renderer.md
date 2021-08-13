**Namespace:** IsoEngine

# class `Renderer`
```csharp
public static class Renderer
```

**Navigate**
- [Methods](#methods)

## Methods
### Texture2D `GetPixel`
```csharp
public static Texture2D GetPixel()
```

### Sprite `GetPixelSprite`
```csharp
public static Sprite GetPixelSprite()
```

### void `Render`
```csharp
public static void Render(GraphicsDevice graphicsDevice, SpriteBatch spriteBatch, EntityManager entityManager, UIManager uiManager, bool visualizeColliders = false)
```

Parameter|Description
---|---
GraphicsDevice **`graphicsDevice`**
SpriteBatch **`spriteBatch`**
EntityManager **`entityManager`**
UIManager **`uiManager`**
bool **`visualizeColliders`** = `false`

### Rectangle `GetRenderBounds`
```csharp
public static Rectangle GetRenderBounds(float x, float y, int w, int h)
```

Parameter|Description
---|---
float **`x`**
float **`y`**
int **`w`**
int **`h`**

### Rectangle `GetRenderBounds`
```csharp
public static Rectangle GetRenderBounds(Vec2 pos, int w, int h)
```

Parameter|Description
---|---
Vec2 **`pos`**
int **`w`**
int **`h`**

### Rectangle `GetRenderBounds`
```csharp
public static Rectangle GetRenderBounds(Entity e)
```

Parameter|Description
---|---
Entity **`e`**

### Rectangle `GetRenderBounds`
```csharp
public static Rectangle GetRenderBounds(TransformAnimation.TransformState transformState)
```

Parameter|Description
---|---
TransformAnimation.TransformState **`transformState`**

### Vec2Int `GetRenderPos`
```csharp
public static Vec2Int GetRenderPos(Entity e)
```

Parameter|Description
---|---
Entity **`e`**

