**Namespace:** Verdant

# class `SpriteSheet`
```csharp
public class SpriteSheet : RenderObject
```


A RenderObject that stores an entire texture sheet, indexed by X,Y coordinates.


**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `SpriteSheet`
```csharp
public SpriteSheet(Texture2D sheetTexture, int spriteW, GraphicsDevice graphicsDevice)
```


Initialize a new SpriteSheet.


Parameter|Description
---|---
Texture2D **`sheetTexture`** | The Texture2D sheet of sprites. Sprites should be in one row, ordered left to right.
int **`spriteW`** | The width of each sprite.
GraphicsDevice **`graphicsDevice`** | The GraphicsDevice to use when cropping.

### public `SpriteSheet`
```csharp
public SpriteSheet(Texture2D sheetTexture, int spriteW, int spriteH, GraphicsDevice graphicsDevice)
```


Initialize a new 2D SpriteSheet.


Parameter|Description
---|---
Texture2D **`sheetTexture`** | The Texture2D sheet of sprites. Sprites should be in a 2D grid of uniform rows and columns.
int **`spriteW`** | The width of each sprite.
int **`spriteH`** | The height of each sprite.
GraphicsDevice **`graphicsDevice`** | The GraphicsDevice to use when cropping.

### public `SpriteSheet`
```csharp
public SpriteSheet(Texture2D[,] sprites)
```


Initialize a new SpriteSheet from an existing array of Texture2Ds.


Parameter|Description
---|---
Texture2D[,] **`sprites`** | The array of Texture2Ds to use.

## Methods
### Texture2D[,] `BuildTexture2DArray`
```csharp
public static Texture2D[,] BuildTexture2DArray(Texture2D sheetTexture, int spriteW, int spriteH, GraphicsDevice graphicsDevice)
```


Crop a single Texture2D sheet into a 2D array of sprites.


**Returns:** A 2D array of all Texture2D sprites in the sheet.

Parameter|Description
---|---
Texture2D **`sheetTexture`** | The Texture2D sheet of sprites.
int **`spriteW`** | The width of each sprite in the sheet.
int **`spriteH`** | The height of each sprite in the sheet.
GraphicsDevice **`graphicsDevice`** | The GraphicsDevice to use when cropping.

### Texture2D `DrawIndex`
```csharp
public override Texture2D DrawIndex(int x, int y = 0)
```


Get the Texture2D of the sprite at the x position (and optionally y position) on the sheet.


**Returns:** The Texture2D sprite located at the given coordinates.

Parameter|Description
---|---
int **`x`** | The x position of the sprite.
int **`y`** = `0` | The y position of the sprite. Defaults to 0 (first row).

### Sprite `GetSprite`
```csharp
public Sprite GetSprite(int x, int y = 0)
```


Get a Sprite representing the Texture2D at the x position (and optionally y position) on the sheet.
NOTE: This function creates a new Sprite every time it is called, use DrawIndex() in a loop.


**Returns:** A Sprite of the Texture2D located at the given coordinates.

Parameter|Description
---|---
int **`x`** | The x position of the sprite.
int **`y`** = `0` | The y position of the sprite.

### Texture2D `Draw`
```csharp
public override Texture2D Draw()
```


Get the first sprite on the sheet. SpriteSheet is intended to be used with DrawIndex.


**Returns:** The Texture2D sprite located at (0, 0) on the sheet.

### int `GetSheetWidth`
```csharp
public int GetSheetWidth()
```


Get width of the sheet (the number of columns of sprites).


**Returns:** The width of the sheet.

### int `GetSheetHeight`
```csharp
public int GetSheetHeight()
```


Get the height of the sheet (the number of rows of sprites).


**Returns:** The height of the sheet.

### Texture2D[,] `GetFullSheet`
```csharp
public Texture2D[,] GetFullSheet()
```


Get a 2D array containing all sprites in the sheet.


**Returns:** A 2D array of Texture2D sprites.

