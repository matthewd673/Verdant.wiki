**Namespace:** Verdant

# class `Animation`
```csharp
public class Animation : RenderObject
```


A RenderObject that automatically displays different frames of an animation when rendered.


**Navigate**
- [Properties](#properties)
- [Structs](#structs)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Looping|Determines if the Animation should loop indefinitely or only play once.|
## Structs
### struct `FrameSet`
```csharp
public struct FrameSet
```

#### public `FrameSet`
```csharp
public FrameSet(int startFrame, int endFrame, int row = 0)
```


Define a new FrameSet.


Parameter|Description
---|---
int **`startFrame`** | The index (x-coordinate) of the first frame of animation.
int **`endFrame`** | The index (x-coordinate) of the last frame of animation.
int **`row`** = `0` | If using a SpriteSheet with multiple rows, the row to pull frames from (y-coordinate).

## Constructors
### public `Animation`
```csharp
public Animation(SpriteSheet sheet, int frameDelay, bool looping = true)
```


Initialize a new Animation.


Parameter|Description
---|---
SpriteSheet **`sheet`** | The SpriteSheet of frames.
int **`frameDelay`** | The number of ticks between each frame.
bool **`looping`** = `true` | Determines if the Animation loops.

### public `Animation`
```csharp
public Animation(SpriteSheet sheet, FrameSet frameSet, int frameDelay, bool looping = true)
```


Initialize a new Animation.


Parameter|Description
---|---
SpriteSheet **`sheet`** | The SpriteSheet of frames.
FrameSet **`frameSet`** | The subset of frames in the SpriteSheet to animate through.
int **`frameDelay`** | The number of ticks between each frame.
bool **`looping`** = `true` | Determines if the Animation loops.

### public `Animation`
```csharp
public Animation(Texture2D sheetTexture, int spriteW, GraphicsDevice graphicsDevice, int frameDelay, bool looping = true)
```


Initialize a new Animation directly from a Texture2D sheet.


Parameter|Description
---|---
Texture2D **`sheetTexture`** | The sheet texture to crop frames from. Frames must be in a single row.
int **`spriteW`** | The width of each sprite in the sheet.
GraphicsDevice **`graphicsDevice`** | The GraphicsDevice to use when cropping the sheet.
int **`frameDelay`** | The number of ticks between each frame.
bool **`looping`** = `true` | Determines if the Animation loops.

### public `Animation`
```csharp
public Animation(Texture2D sheetTexture, int spriteW, GraphicsDevice graphicsDevice, FrameSet frameSet, int frameDelay, bool looping = true)
```


Initialize a new Animation directly from a Texture2D sheet.


Parameter|Description
---|---
Texture2D **`sheetTexture`** | The sheet texture to crop frames from. Frames must be in a single row.
int **`spriteW`** | The width of each sprite in the sheet.
GraphicsDevice **`graphicsDevice`** | The GraphicsDevice to use when cropping the sheet.
FrameSet **`frameSet`** | The subset of frames in the sheet to animate through.
int **`frameDelay`** | The number of ticks between each frame.
bool **`looping`** = `true` | Determines if the Animation loops.

## Methods
### Texture2D `Animate`
```csharp
public Texture2D Animate()
```


Perform the next step of the Animation and return the current frame. Identical to the Draw method inherited from RenderObject.


**Returns:** The current Texture2D frame in the Animation sequence.

### Texture2D `GetCurrentFrame`
```csharp
public Texture2D GetCurrentFrame()
```


Get the current frame of the Animation (without animating further).


**Returns:** The current Texture2D frame in the Animation sequence.

### void `Reset`
```csharp
public void Reset()
```


Reset the Animation to the first frame. The Animation will be marked incomplete, and the number of ticks until next frame will be reset.


### bool `IsComplete`
```csharp
public bool IsComplete()
```


Check if the Animation has been played all the way through. If the Animation loops, it will be marked as complete after the first play.


**Returns:** Returns true if the Animation is complete.

### int `GetLength`
```csharp
public int GetLength()
```


Get the number of frames in the Animation.


**Returns:** The number of frames in the Animation.

### int `GetCurrentFrameIndex`
```csharp
public int GetCurrentFrameIndex()
```


Get the index of the current frame of Animation, relative to the FrameSet's start frame.


**Returns:** The index of the current frame.

### void `SetCurrentFrameIndex`
```csharp
public void SetCurrentFrameIndex(int index)
```


Manually set the index of the current frame of Animation, relative to the FrameSet's start frame.


Parameter|Description
---|---
int **`index`** | The new frame index.

### Texture2D `Draw`
```csharp
public override Texture2D Draw()
```


Perform the next step of the Animation and return the current frame.


**Returns:** The current Texture2D frame in the Animation sequence.

### Texture2D `DrawIndex`
```csharp
public override Texture2D DrawIndex(int index, int j = -1)
```


Get the sprite at the specified index, relative to the FrameSet's start frame.


**Returns:** The sprite at the specified index.

Parameter|Description
---|---
int **`index`** | The frame index to pull from.
int **`j`** = `-1` | The row on the Animation sheet to pull from. By default, the appropriate row as defined by the FrameSet will be used.

### Animation `Copy`
```csharp
public Animation Copy()
```


Copy the settings of the current animation to a new instance.


**Returns:** A new Animation instance.

