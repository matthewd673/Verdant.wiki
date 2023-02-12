**Namespace:** Verdant.Debugging

# class `Log`
```csharp
public static class Log
```


Send messages over UDP to the Verdant LogConsole debug tool.


**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|ConnectionFailed|If the logger fails to establish a WebSockets connection, it will stop attempting to send messages and this value will be true.|
|ClientPort|The port of the game's UdpClient. Should not be changed after the first message is sent.|
|ConsolePort|The port of the LogConsole instance. Should not be changed after the first message is sent.|
## Methods
### void `WriteLine`
```csharp
public static void WriteLine(object value)
```


Send a string to the LogConsole. If the game is not currently connected to the LogConsole, it will attempt to connect (but only once).
NOTE: Log is not intended for production use. WriteLine will not do anything unless the game is running in a debug build.


Parameter|Description
---|---
object **`value`** | The value to write.

