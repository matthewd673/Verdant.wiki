**Namespace:** Verdant

# class `Pathfinder`
```csharp
public class Pathfinder
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|MaxSeekDistance||
|MaxSearchCells||
|LastGoalPosition||
## Constructors
### public `Pathfinder`
```csharp
public Pathfinder(int cellW, int cellH, int maxSeekDistance)
```


Initialize a new Pathfinder.


Parameter|Description
---|---
int **`cellW`** | The width of each cell.
int **`cellH`** | The height of each cell.
int **`maxSeekDistance`** | The maximum distance between a walker and target before the walker stops trying to pathfind. Checked in UpdatePath.

## Methods
### List<Vec2> `UpdatePath`
```csharp
public List<Vec2> UpdatePath(Entity walker, Entity target, Shape walkerCollider, Shape targetCollider)
```


Generate a new path on the current path map with the specified walker and target Entities.


**Returns:** A list of Vec2 points on the path (points are at the center of each PathCell, closest point to walker at index 0).

Parameter|Description
---|---
Entity **`walker`** | The walker Entity.
Entity **`target`** | The target Entity.
Shape **`walkerCollider`** | The specific Collider on the walker Entity to check against.
Shape **`targetCollider`** | The specific Collider on the target Entity to check against.

### List<PathCell> `FindPath`
```csharp
List<PathCell> FindPath(Shape walkerCollider, Shape targetCollider)
```


Find a path between the origin and the target goal.


**Returns:** A list of all PathCells in the path (closest point to target at index 0).

Parameter|Description
---|---
Shape **`walkerCollider`**
Shape **`targetCollider`**

### int `CalculateH`
```csharp
int CalculateH(PathCell cell, PathCell goal)
```


Calcualte the h score of a cell.


**Returns:** The h value.

Parameter|Description
---|---
PathCell **`cell`** | The cell to calculate for.
PathCell **`goal`** | The goal cell.

### List<PathCell> `GetAdjacentCells`
```csharp
List<PathCell> GetAdjacentCells(PathCell focus, List<PathCell> open)
```


Get all walkable cells adjacent to a specified cell.


**Returns:** A list of valid adjacent cells.

Parameter|Description
---|---
PathCell **`focus`** | The cell to search around.
List<PathCell> **`open`** | The list of currently-open cells.

### void `BuildPathMap`
```csharp
public void BuildPathMap<T>(EntityManager entityManager) where T : PhysicsEntity
```


Build the pathfinder's map of obstacles. Automatically built on construction.


Type Parameter|Description
---|---
**`T`** | The type of Entity to treat as an obstacle.

Parameter|Description
---|---
EntityManager **`entityManager`** | The EntityManager to search for obstacles within.

### void `Visualize`
```csharp
public void Visualize(Microsoft.Xna.Framework.Graphics.SpriteBatch spriteBatch)
```


For debugging. Draw a grid visualizing all PathCells (white = walkable).


Parameter|Description
---|---
Microsoft.Xna.Framework.Graphics.SpriteBatch **`spriteBatch`** | The SpriteBatch to use when drawing.

---

# class `PathCell`
```csharp
class PathCell
```


PathCell represents a single cell used by the A* algorithm as implemented in Pathfinder.


**Navigate**
- [Constructors](#constructors)
## Constructors
### public `PathCell`
```csharp
public PathCell(int x, int y)
```


Initialize a new PathCell.


Parameter|Description
---|---
int **`x`** | The x coordinate.
int **`y`** | The y coordinate.

