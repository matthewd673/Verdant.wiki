**Namespace:** Verdant

# class `InputHandler`
```csharp
public static class InputHandler
```

**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|KeyboardState||
|PreviousKeyboardState||
|MouseState||
|PreviousMouseState||
|MouseX||
|MouseY||
|MousePosition||
## Methods
### void `Update`
```csharp
public static void Update()
```


Update the current state of the InputHandler.


### bool `IsMouseFirstPressed`
```csharp
public static bool IsMouseFirstPressed(MouseButton mouseButton = MouseButton.Left)
```


Determine if a mouse button is pressed and was released on the previous frame.


**Returns:** Returns true if the mouse button is pressed and was released on the previous frame. Returns false otherwise.

Parameter|Description
---|---
MouseButton **`mouseButton`** = `MouseButton.Left` | The mouse button to check. Defaults to LEFT.

### bool `IsMouseFirstReleased`
```csharp
public static bool IsMouseFirstReleased(MouseButton mouseButton = MouseButton.Left)
```


Determine if a mouse button is released and was pressed on the previous frame.


**Returns:** Returns true if the mouse button is released and was pressed on the last frame. Returns false otherwise.

Parameter|Description
---|---
MouseButton **`mouseButton`** = `MouseButton.Left` | The mouse button to check. Defaults to LEFT.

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

