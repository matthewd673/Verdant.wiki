**Namespace:** Verdant

# class `Entity`
```csharp
[ Serializable ] public class Entity : Body
```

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
|Width|The draw width of the Entity.|
|Height||
|HalfWidth||
|HalfHeight||
|SetZIndexToBase||
|ZIndex|The z-index, used for sorting and depth-based rendering.|
|ForRemoval|Determines if the Entity should be removed at the end of thenext update loop.|
## Constructors
### public `Entity`
```csharp
public Entity(RenderObject sprite, Vec2 position, int width, int height, float mass = 1f) :
            base()
```


Initialize a new Entity.


Parameter|Description
---|---
RenderObject **`sprite`** | The Entity's sprite.
Vec2 **`position`** | The position of the center of the Entity.
int **`width`** | The width of the Entity. Defaults to the width of the RenderObject.
int **`height`** | The height of the Entity. Defaults to the height of the RenderObject.
float **`mass`** = `1f` | The mass of the Entity's Body. 0 = infinite mass.

## Methods
### void `InitializeBody`
```csharp
protected virtual void InitializeBody()
```


Generate the Components and properties for the underlying physics body. By default, Entities are Boxes with 100% angular friction (cannot rotate).


### void `Move`
```csharp
public override void Move()
```


Perform physics movement for the Entity, called in the EntityManager physics loop.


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

