**Namespace:** Verdant

# class `Animation`
```csharp
public class Animation : SpriteSheet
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
|Complete|Is true after a non-looping Animation has completed or a looping Animation has completed at least one loop.|
|FrameIndex|The current frame of Animation, relative to the FrameSet's start frame.|
|Count|The number of frames in the Animation|
|Loops|The number of loops the Animation has completed.|
|Callback|A callback that will be called every time an Animation complete a loop.|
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
public Animation(Texture2D sheetTexture, int spriteWidth, int frameDelay, bool looping = true) : base(sheetTexture, spriteWidth)
```


Initialize a new Animation.


Parameter|Description
---|---
Texture2D **`sheetTexture`** | The Texture2D sheet of sprites. Sprites should be in one row, ordered left to right.
int **`spriteWidth`** | The width of each sprite.
int **`frameDelay`** | The number of ticks between each frame.
bool **`looping`** = `true` | Determines if the Animation loops.

### public `Animation`
```csharp
public Animation(Texture2D sheetTexture, int spriteWidth, FrameSet frameSet, int frameDelay, bool looping = true) : base(sheetTexture, spriteWidth)
```


Initialize a new Animation.


Parameter|Description
---|---
Texture2D **`sheetTexture`** | The Texture2D sheet of sprites. Sprites should be in one row, ordered left to right.
int **`spriteWidth`**
FrameSet **`frameSet`** | The subset of frames in the SpriteSheet to animate through.
int **`frameDelay`** | The number of ticks between each frame.
bool **`looping`** = `true` | Determines if the Animation loops.

## Methods
### void `Reset`
```csharp
public void Reset()
```


Reset the Animation to the first frame. The Animation will be marked incomplete, and the number of ticks until next frame will be reset.


### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch, Rectangle bounds)
```


Perform the next step of the Animation and return the current frame.


**Returns:** The current Texture2D frame in the Animation sequence.

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Rectangle **`bounds`**

### Animation `Copy`
```csharp
public Animation Copy()
```


Copy the settings of the current animation to a new instance.


**Returns:** A new Animation instance.

