**Namespace:** IsoEngine

# class `SceneManager`
```csharp
public class SceneManager
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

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
public SceneManager(List<Scene> scenes, Scene activeScene)
```


Initialize a new SceneManager with a group of Scenes, and specify one Scene to become the current active Scene.


Parameter|Description
---|---
List<Scene> **`scenes`** | The list of Scenes to initialize with.
Scene **`activeScene`** | The Scene to be made active. It does not need to be included in the Scene list, but it should be.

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

### Scene `GetActiveScene`
```csharp
public Scene GetActiveScene()
```


Get the current active Scene.


**Returns:** The current active Scene.

### void `SetActiveScene`
```csharp
public void SetActiveScene(Scene activeScene)
```


Set the currently active Scene. It does not need to be managed by this SceneManager, but it should be.


Parameter|Description
---|---
Scene **`activeScene`** | The scene to make active.

