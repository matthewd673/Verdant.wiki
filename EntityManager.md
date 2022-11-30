**Namespace:** Verdant

# class `EntityManager`
```csharp
public class EntityManager
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|CellSize||
|EntityCount||
|EntityUpdateCount||
|PhysicsEntityUpdateCount||
## Constructors
### public `EntityManager`
```csharp
public EntityManager()
```


Initialize a new EntityManager.


### public `EntityManager`
```csharp
public EntityManager(int cellSize)
```


Initialize a new EntityManager.


Parameter|Description
---|---
int **`cellSize`** | The size of each cell to use when organizing Entities in the hash table.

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

### void `ApplyQueues`
```csharp
public void ApplyQueues()
```


Force the Entities in the add and remove queues to be added/removed to the manager. DO NOT USE WITHIN UPDATE LOOP.


### List<Entity> `GetAllEntities`
```csharp
public List<Entity> GetAllEntities()
```


Get a list of all Entities currently in the manager.


**Returns:** A list of all managed Entities.

### List<T> `GetAllEntitiesOfType`
```csharp
public List<T> GetAllEntitiesOfType<T>() where T : Entity
```


Get all Entities of a current type currently in the manager.


**Returns:** A list of Entities of the given type in the manager.

Type Parameter|Description
---|---
**`T`** | The type of Entity to search for.

### List<Entity> `GetNearEntities`
```csharp
public List<Entity> GetNearEntities(Entity e)
```


Get a list of all Entities near the given Entity. Check is performed in Entity's table cell and all neighboring cells.


**Returns:** A list of all near Entities.

Parameter|Description
---|---
Entity **`e`** | The Entity to search near.

### List<TEntity> `GetNearEntitiesOfType`
```csharp
public List<TEntity> GetNearEntitiesOfType<TEntity>(Entity e) where TEntity : Entity
```


Get a list of all Entities of a given type near the given Entity. Check is performed in the Entity's table cell and all neighboring cells.


**Returns:** A list of all near Entities of the given type.

Type Parameter|Description
---|---
**`TEntity`** | The type of Entity to check for.

Parameter|Description
---|---
Entity **`e`** | The Entity to search near.

### List<Entity> `GetEntitiesInBounds`
```csharp
public List<Entity> GetEntitiesInBounds(float x, float y, int w, int h)
```


Get a list of all Entities bounded by a given rectangle. Entities are guaranteed to be within 1 cell of the bounds, but may not actually fall inside the bounds.


**Returns:** A list of all bounded Entities.

Parameter|Description
---|---
float **`x`** | The x position of the rectangle.
float **`y`** | The y position of the rectangle.
int **`w`** | The width of the rectangle.
int **`h`** | The height of the rectangle.

### List<Entity> `GetEntitiesInBounds`
```csharp
public List<Entity> GetEntitiesInBounds(Vec2 pos, int w, int h)
```


Get a list of all Entities bounded by a given rectangle. Entities are guaranteed to be within 1 cell of the bounds, but may not actually fall inside the bounds.


**Returns:** A list of all bounded Entities.

Parameter|Description
---|---
Vec2 **`pos`** | The position of the rectangle.
int **`w`** | The width of the rectangle.
int **`h`** | The height of the rectangle.

### List<TEntity> `GetEntitiesInBoundsOfType`
```csharp
public List<TEntity> GetEntitiesInBoundsOfType<TEntity>(float x, float y, int w, int h) where TEntity : Entity
```


Get a list of all Entities of a given type bounded by a given rectangle. Entities are guaranteed to be within 1 cell of the bounds, but may not actually fall inside the bounds.


**Returns:** A list of all bounded Entities.

Type Parameter|Description
---|---
**`TEntity`** | The type of Entity to check for.

Parameter|Description
---|---
float **`x`** | The x position of the rectangle.
float **`y`** | The y position of the rectangle.
int **`w`** | The width of the rectangle.
int **`h`** | The height of the rectangle.

### List<TEntity> `GetEntitiesInBoundsOfType`
```csharp
public List<TEntity> GetEntitiesInBoundsOfType<TEntity>(Vec2 pos, int w, int h) where TEntity : Entity
```


Get a list of all Entities of a given type bounded by a given rectangle. Entities are guaranteed to be within 1 cell of the bounds, but may not actually fall inside the bounds.


**Returns:** A list of all bounded Entities.

Type Parameter|Description
---|---
**`TEntity`** | The type of Entity to check for.

Parameter|Description
---|---
Vec2 **`pos`** | The position of the rectangle.
int **`w`** | The width of the rectangle.
int **`h`** | The height of the rectangle.

### List<Entity> `GetAllColliding`
```csharp
public List<Entity> GetAllColliding(Entity e, bool onlyTriggers = false, bool onlySolids = false)
```


Get a list of all Entities currently colliding with the specified Entity.


**Returns:** A list containing all colliding Entities.

Parameter|Description
---|---
Entity **`e`** | The Entity used to check collisions. By default, all of the Entity's colliders will be checked.
bool **`onlyTriggers`** = `false` | If true, only Colliders marked as triggers will be checked.
bool **`onlySolids`** = `false` | If true, only Colliders not marked as triggers will be checked.

### List<TEntity> `GetAllCollidingOfType`
```csharp
public List<TEntity> GetAllCollidingOfType<TEntity>(Entity e, bool onlyTriggers = false, bool onlySolids = false) where TEntity : PhysicsEntity
```


Get a list of all PhysicsEntities of a given type currently colliding with the specified Entity.


**Returns:** A list containing all colliding Entities.

Type Parameter|Description
---|---
**`TEntity`** | The type of PhysicsEntity to check for.

Parameter|Description
---|---
Entity **`e`** | The PhysicsEntity used to check collisions against.
bool **`onlyTriggers`** = `false` | If true, only PhysicsEntities marked as triggers will be checked.
bool **`onlySolids`** = `false` | If true, only PhysicsEntities not marked as triggers will be checked.

### List<PhysicsEntity> `CheckRectCollisions`
```csharp
public List<PhysicsEntity> CheckRectCollisions(float x, float y, int w, int h, bool onlyTriggers = false, bool onlySolids = false, List<PhysicsEntity> ignoreList = null)
```


Get a list of all Entities intersecting with a given rectangle.


**Returns:** A list of all colliding PhysicsEntities of the given type.

Parameter|Description
---|---
float **`x`** | The x coordinate of the rectangle.
float **`y`** | The y coordinate of the rectangle.
int **`w`** | The width of the rectangle.
int **`h`** | The height of the rectangle.
bool **`onlyTriggers`** = `false` | If true, only PhysicsEntities marked as triggers will be checked.
bool **`onlySolids`** = `false` | If true, only PhysicsEntities not marked as triggers will be checked.
List<PhysicsEntity> **`ignoreList`** = `null` | A list of PhysicsEntities to exclude from the check.

### List<TEntity> `CheckRectCollisionsWithType`
```csharp
public List<TEntity> CheckRectCollisionsWithType<TEntity>(float x, float y, int w, int h, bool onlyTriggers = false, bool onlySolids = false, List<TEntity> ignoreList = null) where TEntity : PhysicsEntity
```


Get a list of all Entities of a given type intersecting with a given rectangle.


**Returns:** A list of all colliding Entities of the given type.

Type Parameter|Description
---|---
**`TEntity`** | The type of Entity to check for.

Parameter|Description
---|---
float **`x`** | The x coordinate of the rectangle.
float **`y`** | The y coordinate of the rectangle.
int **`w`** | The width of the rectangle.
int **`h`** | The height of the rectangle.
bool **`onlyTriggers`** = `false` | If true, only Colliders marked as triggers will be checked.
bool **`onlySolids`** = `false` | If true, only Colliders not marked as triggers will be checked.
List<TEntity> **`ignoreList`** = `null` | A list of all Entities to exclude from the check.

### void `MoveEntityCell`
```csharp
protected void MoveEntityCell(Entity e)
```


Move an Entity from one cell in the table to another. The Entity will be moved from its PreviousKey to its Key. Called by Update if it detects that an Entity's key has changed.


Parameter|Description
---|---
Entity **`e`** | The Entity to move.

### void `PhysicsLoop`
```csharp
protected void PhysicsLoop(List<PhysicsEntity> updateList)
```

Parameter|Description
---|---
List<PhysicsEntity> **`updateList`**

### void `UpdateList`
```csharp
protected virtual void UpdateList(List<Entity> updateList)
```


Update all Entities in a given list. Called by the Update function (which provides an appropriate list).


Parameter|Description
---|---
List<Entity> **`updateList`** | The list of Entities to update.

### void `Update`
```csharp
public void Update(UpdateMode updateMode = UpdateMode.All)
```


Update the EntityManager.


Parameter|Description
---|---
UpdateMode **`updateMode`** = `UpdateMode.All` | The UpdateMode to use.

### Vec2Int `GetCellFromKey`
```csharp
public Vec2Int GetCellFromKey(string key)
```


Given an Entity key value, get the coordinates of the corresponding cell.


**Returns:** A Vec2Int containing the coordinates of the cell corresponding to the key.

Parameter|Description
---|---
string **`key`** | The key value.

### string `GetKeyFromCell`
```csharp
public string GetKeyFromCell(int x, int y)
```


Given cell coordinates, build the proper Entity key.


**Returns:** An Entity key.

Parameter|Description
---|---
int **`x`** | The cell x.
int **`y`** | The cell y.

### string `GetKeyFromCell`
```csharp
public string GetKeyFromCell(Vec2Int cell)
```


Given a Vec2 representing cell coordinates, build the proper Entity key.


**Returns:** An Entity key.

Parameter|Description
---|---
Vec2Int **`cell`** | The cell coordinates.

### string `GetKeyFromPos`
```csharp
public string GetKeyFromPos(float x, float y)
```


Given a position in the world, build an appropriate Entity key.


**Returns:** An Entity key.

Parameter|Description
---|---
float **`x`** | The x position.
float **`y`** | The y position.

### string `GetKeyFromPos`
```csharp
public string GetKeyFromPos(Vec2 pos)
```


Given a position in the world, build an appropriate Entity key.


**Returns:** An Entity key.

Parameter|Description
---|---
Vec2 **`pos`** | The position.

