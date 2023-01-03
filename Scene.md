**Namespace:** Verdant

# class `Scene`
```csharp
public class Scene
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ID||
|Manager||
|Camera||
|EntityManager||
|UIManager||
|DeltaTime||
## Constructors
### public `Scene`
```csharp
public Scene(string id)
```


Create a new Scene. It will not be initialized immediately.


Parameter|Description
---|---
string **`id`** | The ID of the Scene. Two Scenes in the same Manager cannot have the same ID.

## Methods
### void `Initialize`
```csharp
public virtual void Initialize()
```


Perform basic initialization of the scene (create an EntityManager and UIManager). Can also be called to reset the scene.


### void `Update`
```csharp
public virtual void Update(GameTime gameTime)
```


Perform the basic update loop. Update all managers in the scene, and the InputHandler.
The MonoGame GameTime

Parameter|Description
---|---
GameTime **`gameTime`** | The MonoGame GameTime

