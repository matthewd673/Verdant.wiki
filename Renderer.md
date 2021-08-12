**Namespace:** IsoEngine

# class `Renderer`
```csharp
public static class Renderer
```

**Navigate**
- [Methods](#methods)

## Methods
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

### Vec2Int `GetRenderPos`
```csharp
public static Vec2Int GetRenderPos(Entity e)
```

Parameter|Description
---|---
Entity **`e`**

