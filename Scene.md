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
public Scene(int id)
```


Create a new Scene. It will not be initialized immediately.


Parameter|Description
---|---
int **`id`** | The ID of the Scene. Two Scenes in the same Manager cannot have the same ID.

## Methods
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


