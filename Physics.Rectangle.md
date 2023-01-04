**Namespace:** Verdant.Physics

# class `Rectangle`
```csharp
public class Rectangle : Shape
```


A rectangle shape, which can rotate.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Length||
|Width||
|Angle|The angle of the Rectangle's rotation.|
## Constructors
### public `Rectangle`
```csharp
public Rectangle(float x1, float y1, float x2, float y2, float width)
```


Initialize a new Rectangle shape.


Parameter|Description
---|---
float **`x1`** | The X component of the Rectangle's start position (centered).
float **`y1`** | The Y component of the Rectangle's start position.
float **`x2`** | The X component of the Rectangle's end position (centered).
float **`y2`** | The Y component of the Rectangle's end position.
float **`width`** | The width of the Rectangle.

## Methods
### void `CalculateVertices`
```csharp
public void CalculateVertices()
```


Update the Rectangle's vertices according to the current position and rotation.


### void `Draw`
```csharp
public override void Draw(SpriteBatch spriteBatch, Camera camera, Color color)
```

Parameter|Description
---|---
SpriteBatch **`spriteBatch`**
Camera **`camera`**
Color **`color`**

