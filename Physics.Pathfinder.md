**Namespace:** Verdant.Physics

# class `Pathfinder`
```csharp
public class Pathfinder
```


Generates a path map from the Entities in a given Manager and finds valid paths between Entities that avoid obstacles.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|MaxSeekDistance|The maximum distance from walker to target that the walker will seek to traverse.|
|MaxSearchCells|The maximum number of cells that may be searched when pathfinding.|
|LastGoalPosition|The last goal point that a walker attempted to reach.|
## Constructors
### public `Pathfinder`
```csharp
public Pathfinder(int cellWidth, int cellHeight, int maxSeekDistance)
```


Initialize a new Pathfinder.


Parameter|Description
---|---
int **`cellWidth`** | The width of each cell.
int **`cellHeight`** | The height of each cell.
int **`maxSeekDistance`** | The maximum distance between a walker and target before the walker stops trying to pathfind.

## Methods
### List<Vec2> `FindPath`
```csharp
public List<Vec2> FindPath(Vec2 start, Vec2 end, int maxSeekDistance = -1)
```


Generate a new path on the current map between the two points.


**Returns:** A list of Vec2 points on the path (points are at the center of each PathCell, closest point to walker at index 0).

Parameter|Description
---|---
Vec2 **`start`** | The start position.
Vec2 **`end`** | The end position.
int **`maxSeekDistance`** = `-1` | The maximum distance between points to traverse. If omitted, the default MaxSeekDistance will be used.

### List<Vec2> `FindPath`
```csharp
public List<Vec2> FindPath(Shape walkerCollider, Shape targetCollider, int maxSeekDistance = -1)
```


Generate a new path on the current map with the specified walker and target Entities.


**Returns:** A list of Vec2 points on the path (points are at the center of each PathCell, closest point to walker at index 0).

Parameter|Description
---|---
Shape **`walkerCollider`** | The specific physics Component on the walker Entity to check against.
Shape **`targetCollider`** | The specific physics Component on the target Entity to check against.
int **`maxSeekDistance`** = `-1` | The maximum distance from walker to target that the walker will seek to traverse. If omitted, the default MaxSeekDistance will be used.

### List<Vec2> `FindPath`
```csharp
public List<Vec2> FindPath(PhysicsEntity walker, PhysicsEntity target, int maxSeekDistance = -1)
```


Generate a new path on the current map with the specified walker and target Entities.


**Returns:** A list of Vec2 points on the path (points are at the center of each PathCell, closest point to walker at index 0).

Parameter|Description
---|---
PhysicsEntity **`walker`** | The walker Entity.
PhysicsEntity **`target`** | The target Entity.
int **`maxSeekDistance`** = `-1` | The maximum distance from walker to target that the walker will seek to traverse. If omitted, the default MaxSeekDistance will be used.

### List<Vec2> `GeneratePath`
```csharp
List<Vec2> GeneratePath(Vec2 walkerPosition, Vec2 targetPosition)
```


Find a path between the origin and the target goal.


**Returns:** A list of all points in the path (where [0] is the target's current tile). Points are marked as the center of a PathCell.

Parameter|Description
---|---
Vec2 **`walkerPosition`**
Vec2 **`targetPosition`**

### int `CalculateH`
```csharp
private static int CalculateH(PathCell cell, PathCell goal)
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
public void BuildPathMap<T>(EntityManager entityManager, Vec2 topLeft = null, Vec2 bottomRight = null) where T : PhysicsEntity
```


Build the pathfinder's map of obstacles. Only Entities of a given type will be treated as obstacles.


Type Parameter|Description
---|---
**`T`** | The type of Entity to treat as an obstacle.

Parameter|Description
---|---
EntityManager **`entityManager`** | The EntityManager to search for obstacles within.
Vec2 **`topLeft`** = `null` | The top left corner of the path map's bounds.
Vec2 **`bottomRight`** = `null` | The bottom right corner of the path map's bounds.

### void `BuildPathMap`
```csharp
public void BuildPathMap(EntityManager entityManager, Vec2 topLeft = null, Vec2 bottomRight = null)
```


Build the Pathfinder's map of obstacles.


Parameter|Description
---|---
EntityManager **`entityManager`** | The EntityManager to search for obstacles within.
Vec2 **`topLeft`** = `null` | The top left corner of the path map's bounds.
Vec2 **`bottomRight`** = `null` | The bottom right corner of the path map's bounds.

### bool `IsOpen`
```csharp
public bool IsOpen(float x, float y)
```


Check if the cell at a given point is open (can be traversed).


Parameter|Description
---|---
float **`x`** | The x coordinate.
float **`y`** | The y coordinate.

### void `Visualize`
```csharp
public void Visualize(Microsoft.Xna.Framework.Graphics.SpriteBatch spriteBatch, Camera camera)
```


For debugging. Draw a grid visualizing all PathCells (white = walkable).


Parameter|Description
---|---
Microsoft.Xna.Framework.Graphics.SpriteBatch **`spriteBatch`** | The SpriteBatch to use when drawing.
Camera **`camera`**

---

# class `PathCell`
```csharp
class PathCell
```


PathCell represents a single cell used by the A* algorithm as implemented in Pathfinder.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
## Properties
|Property|Description|
|---|---|
|X||
|Y||
|F||
|G||
|H||
|Parent||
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

