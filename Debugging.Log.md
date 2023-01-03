**Namespace:** Verdant.Debugging

# class `Log`
```csharp
public static class Log
```

**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ConnectionFailed|If the logger fails to establish a WebSockets connection, it will stop attempting to send messages and this value will be true.|
## Methods
### void `WriteLine`
```csharp
public static void WriteLine(object value)
```


Send a string to the LogConsole. If the game is not currently connected to the LogConsole, it will attempt to connect (but only once).
NOTE: Log is not intended for production use. WriteLine will not do anything unless it is called in a debug build.


Parameter|Description
---|---
object **`value`** | The value to write.

