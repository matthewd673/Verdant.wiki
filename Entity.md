**Namespace:** Verdant

# class `Entity`
```csharp
public class Entity
```


An object within the game world, to be extended for every type of object in the game.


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
|ForRemoval|Determines if the Entity should be removed at the end of thenext update loop.|
## Constructors
### public `Entity`
```csharp
public Entity(RenderObject sprite, Vec2 position, int width = -1, int height = -1) :
            base()
```


Initialize a new Entity.


Parameter|Description
---|---
RenderObject **`sprite`** | The Entity's sprite.
Vec2 **`position`** | The position of the center of the Entity.
int **`width`** = `-1` | The width of the Entity. Defaults to the width of the RenderObject.
int **`height`** = `-1` | The height of the Entity. Defaults to the height of the RenderObject.

## Methods
### void `Update`
```csharp
public virtual void Update()
```


Perform the Entity's basic update actions - a good place to look for input events. Called in the EntityManager update loop.


### void `ApplyTransformState`
```csharp
public void ApplyTransformState(TransformState state)
```


Set the Entity's bounds and rotation to be equal to those of a given TransformState.


Parameter|Description
---|---
TransformState **`state`** | The TransformState to mirror.

### void `Draw`
```csharp
public virtual void Draw(SpriteBatch spriteBatch)
```


Perfom a basic render of the Entity.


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

