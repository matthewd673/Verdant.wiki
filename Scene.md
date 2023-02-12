**Namespace:** Verdant

# class `Scene`
```csharp
public class Scene
```


Contains managers and other game state information, independent from other Scenes.


**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ID|The ID of the Scene within its manager.|
|Manager|The SceneManager that manages the Scene.|
|Camera|The Camera used to render the Scene.|
|EntityManager|The EntityManager controlled by the Scene.|
|UIManager|The UIManager controlled by the Scene.|
|DeltaTime|The last Update call delta time (based on frame rate). This is not representative of the amount of time the Update call actually took to compute.|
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

### void `Draw`
```csharp
public virtual void Draw(SpriteBatch spriteBatch)
```


Render the Scene through its Camera.


Parameter|Description
---|---
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.

