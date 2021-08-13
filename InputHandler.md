**Namespace:** IsoEngine

# class `InputHandler`
```csharp
public static class InputHandler
```

**Navigate**
- [Methods](#methods)

## Methods
### void `Update`
```csharp
public static void Update()
```


Update the current state of the InputHandler.


### KeyboardState `GetKeyboardState`
```csharp
public static KeyboardState GetKeyboardState()
```


Get the current KeyboardState.


**Returns:** A KeyboardState.

### KeyboardState `GetPreviousKeyboardState`
```csharp
public static KeyboardState GetPreviousKeyboardState()
```


Get the KeyboardState from the previous frame.


**Returns:** A KeyboardState.

### MouseState `GetMouseState`
```csharp
public static MouseState GetMouseState()
```


Get the current MouseState.


**Returns:** A MouseState.

### MouseState `GetPreviousMouseState`
```csharp
public static MouseState GetPreviousMouseState()
```


Get the MouseState from the previous frame.


**Returns:** A MouseState.

### bool `IsMouseFirstPressed`
```csharp
public static bool IsMouseFirstPressed(MouseButton mouseButton = MouseButton.LEFT)
```


Determine if a mouse button is pressed and was released on the previous frame.


**Returns:** Returns true if the mouse button is pressed and was released on the previous frame. Returns false otherwise.

Parameter|Description
---|---
MouseButton **`mouseButton`** = `MouseButton.LEFT` | The mouse button to check. Defaults to LEFT.

### bool `IsMouseFirstReleased`
```csharp
public static bool IsMouseFirstReleased(MouseButton mouseButton = MouseButton.LEFT)
```


Determine if a mouse button is released and was pressed on the previous frame.


**Returns:** Returns true if the mouse button is released and was pressed on the last frame. Returns false otherwise.

Parameter|Description
---|---
MouseButton **`mouseButton`** = `MouseButton.LEFT` | The mouse button to check. Defaults to LEFT.

### bool `IsKeyFirstPressed`
```csharp
public static bool IsKeyFirstPressed(Keys key)
```


Determine if a given key is pressed and was released on the previous frame.


**Returns:** Returns true if the key is pressed and was released on the previous frame. Returns false otherwise.

Parameter|Description
---|---
Keys **`key`** | The key to check.

### bool `IsKeyFirstReleased`
```csharp
public static bool IsKeyFirstReleased(Keys key)
```


Determine if a given key is released and was pressed on the previous frame.


**Returns:** Returns true if the key is released and was pressed on the previous frame. Returns false otherwise.

Parameter|Description
---|---
Keys **`key`** | The key to check.

### Vec2Int `GetMouseDelta`
```csharp
public static Vec2Int GetMouseDelta()
```


Get the distance the mouse has travelled since the previous frame.


**Returns:** A Vec2Int representing the distance the mouse has travelled.

