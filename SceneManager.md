**Namespace:** Verdant

# class `SceneManager`
```csharp
public class SceneManager
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ActiveScene||
|HasActive||
|ActiveID||
## Constructors
### public `SceneManager`
```csharp
public SceneManager()
```


Initialize a new SceneManager.


### public `SceneManager`
```csharp
public SceneManager(Scene initialScene)
```


Initialize a new SceneManager and add a Scene (which will be made active).


Parameter|Description
---|---
Scene **`initialScene`** | The initial Scene in the manager.

### public `SceneManager`
```csharp
public SceneManager(List<Scene> scenes)
```


Initialize a new SceneManager with a group of Scenes. The first Scene in the list will be made active.


Parameter|Description
---|---
List<Scene> **`scenes`** | The list of Scenes to initialize with.

### public `SceneManager`
```csharp
public SceneManager(List<Scene> scenes, int activeId)
```


Initialize a new SceneManager with a group of Scenes, and specify one Scene to become the current active Scene.


Parameter|Description
---|---
List<Scene> **`scenes`** | The list of Scenes to initialize with.
int **`activeId`** | The ID of the Scene to be made active.

## Methods
### void `AddScene`
```csharp
public void AddScene(Scene s, bool automaticallyMakeActive = true)
```


Add a Scene to the manager.


Parameter|Description
---|---
Scene **`s`** | The Scene to be added.
bool **`automaticallyMakeActive`** = `true` | Determines if the Scene will be made active if there is not another Scene currently active.

### void `Update`
```csharp
public void Update()
```


Update the active Scene, if there is one.


