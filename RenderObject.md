**Namespace:** Verdant

# class `RenderObject`
```csharp
public abstract class RenderObject
```


An object, attached to an Entity, that determines what texture is used when rendering.


**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Width|The draw width of the RenderObject.|
|Height|The draw height of the RenderObject.|
## Methods
### Texture2D `Draw`
```csharp
public abstract Texture2D Draw()
```


Draw the RenderObject.


**Returns:** A Texture2D representing the current state of the RenderObject.

### Texture2D `DrawIndex`
```csharp
public abstract Texture2D DrawIndex(int i, int j = 0)
```


Draw the frame at a specific index within the RenderObject.


Parameter|Description
---|---
int **`i`** | The X coordinate.
int **`j`** = `0` | The Y coordinate. Some RenderObjects with multiple frames may not index them with Y coordinates.

