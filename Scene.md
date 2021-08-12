**Namespace:** IsoEngine

# class `Scene`
```csharp
public class Scene
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `Scene`
```csharp
public Scene()
```


Create a new Scene. It will not be initialized immediately.


## Methods
### void `SetManager`
```csharp
public void SetManager(SceneManager manager)
```


Manually set the scene's manager.


Parameter|Description
---|---
SceneManager **`manager`** | The new parent SceneManager.

### SceneManager `GetManager`
```csharp
public SceneManager GetManager()
```


Get the Scene's current manager;


**Returns:** The current parent SceneManager.

### void `Initialize`
```csharp
public virtual void Initialize()
```


Perform basic initialization of the scene (create an EntityManager and UIManager). Can also be called to reset the scene.


### void `Update`
```csharp
public virtual void Update()
```


Perform the basic update loop. Update all managers in the scene, and the InputHandler.


