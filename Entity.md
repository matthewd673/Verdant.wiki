**Namespace:** Verdant

# class `Entity`
```csharp
public class Entity
```


An object within the game world, to be extended for every unique object in the game.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Manager|The EntityManager that manages this Entity.|
|Key|The key of the Entity within the manager's hash table.|
|PreviousKey|The key of the Entity at the end of the last update.|
|Sprite|The RenderObject used to draw this Entity.|
|Position|The position (center) of the Entity.|
|Width|The draw width of the Entity.|
|Height|The draw height of the Entity.|
|HalfWidth||
|HalfHeight||
|ZIndexMode|The method by which to update the ZIndex.|
|ZIndex|The z-index, used for sorting and depth-based rendering.|
|TransformState|A TransformState that is automatically applied to the Entity when rendering.|
|ForRemoval|Determines if the Entity should be removed at the end of thenext update loop.|
## Constructors
### public `Entity`
```csharp
public Entity(RenderObject sprite, Vec2 position, float width = -1, float height = -1)
```


Initialize a new Entity.


Parameter|Description
---|---
RenderObject **`sprite`** | The Entity's sprite.
Vec2 **`position`** | The position of the center of the Entity.
float **`width`** = `-1` | The width of the Entity. Defaults to the width of the RenderObject.
float **`height`** = `-1` | The height of the Entity. Defaults to the height of the RenderObject.

## Methods
### void `Update`
```csharp
public virtual void Update()
```


Perform the Entity's basic update actions - a good place to look for input events. Called in the EntityManager update loop.


### void `Draw`
```csharp
public virtual void Draw(SpriteBatch spriteBatch)
```


Draw the Entity.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to draw with.

### bool `IsType`
```csharp
public bool IsType(Type t)
```


Check if this Entity is of a given type.


**Returns:** True if the Entity is of the given type or is a subclass of the given type.

Parameter|Description
---|---
Type **`t`** | The type.

