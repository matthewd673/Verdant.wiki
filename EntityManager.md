**Namespace:** IsoEngine

# class `EntityManager`
```csharp
public class EntityManager
```

**Navigate**
- [Methods](#methods)

## Methods
### void `AddEntity`
```csharp
public void AddEntity(Entity e)
```


Add an Entity to the manager, and mark this instance as its manager.


Parameter|Description
---|---
Entity **`e`** | The Entity to add.

### void `AddEntityRange`
```csharp
public void AddEntityRange(List<Entity> l)
```


Add a list of Entities to the manager, and mark this instance as the manager of all of the Entities.


Parameter|Description
---|---
List<Entity> **`l`** | The list of Entities to add.

### void `RemoveEntity`
```csharp
public void RemoveEntity(Entity e)
```


Remove an Entity from the list, and mark its manager as null.


Parameter|Description
---|---
Entity **`e`** | The Entity to remove.

### void `ForceApplyQueues`
```csharp
public void ForceApplyQueues()
```


Force the Entities in the add and remove queues to be added/removed to the manager. DO NOT USE WITHIN UPDATE LOOP.


### List<Entity> `GetEntities`
```csharp
public List<Entity> GetEntities()
```


Get a list of all Entities currently in the manager.


**Returns:** A list of all managed Entities.

### List<Entity> `GetAllColliding`
```csharp
public List<Entity> GetAllColliding(Entity e, Collider specificCollider = null, bool onlyTriggers = false, bool onlySolids = false, Type onlyType = null)
```


Get a list of all Entities currently colliding with the specified Entity.


**Returns:** A list containing all colliding Entities.

Parameter|Description
---|---
Entity **`e`** | The Entity used to check collisions. By default, all of the Entity's colliders will be checked.
Collider **`specificCollider`** = `null` | Specify a single collider to check against. Useful if the Entity has more than one Collider attached to it.
bool **`onlyTriggers`** = `false` | If true, only Colliders marked as triggers will be checked.
bool **`onlySolids`** = `false` | If true, only Colliders not marked as triggers will be checked.
Type **`onlyType`** = `null` | Exclude all Entities from list that aren't of a specified type.

### List<Entity> `CheckRectCollisions`
```csharp
public List<Entity> CheckRectCollisions(float x, float y, int w, int h, bool onlyTriggers = false, bool onlySolids = false, Type onlyType = null, Entity ignoreEntity = null)
```


Get a list of all Entities intersecting with a given rectangle.


**Returns:** A list of all colliding Entities.

Parameter|Description
---|---
float **`x`** | The x coordinate of the rectangle.
float **`y`** | The y coordinate of the rectangle.
int **`w`** | The width of the rectangle.
int **`h`** | The height of the rectangle.
bool **`onlyTriggers`** = `false` | If true, only Colliders marked as triggers will be checked.
bool **`onlySolids`** = `false` | If true, only Colliders not marked as triggers will be checked.
Type **`onlyType`** = `null` | Exclude all Entities from list that aren't of a specified type.
Entity **`ignoreEntity`** = `null` | Exclude a specified Entity from the list.

### List<T> `GetAllEntitiesOfType`
```csharp
public List<T> GetAllEntitiesOfType<T>() where T : Entity
```


Get all Entities of a current type currently in the manager.


**Returns:** A list of Entities of the given type in the manager.

Type Parameter|Description
---|---
**`T`** | The type of Entity to search for.

### void `Update`
```csharp
public void Update()
```


Update all Entities in the manager.


