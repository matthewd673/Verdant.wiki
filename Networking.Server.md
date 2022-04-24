**Namespace:** Verdant.Networking

# class `Server`
```csharp
internal class Server
```

**Navigate**
- [Properties](#properties)
- [Structs](#structs)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|Connected||
|BytesRecieved||
|BytesSent||
|Type||
|Data||
|Incoming||
|NetId||
|Position||
|Velocity||
## Structs
### struct `Message`
```csharp
public struct Message
```

#### public `Message`
```csharp
public Message(NetworkManager.MessageType type, byte[] data, bool incoming)
```

Parameter|Description
---|---
NetworkManager.MessageType **`type`**
byte[] **`data`**
bool **`incoming`**

#### public `Message`
```csharp
public Message(NetworkManager.MessageType type, bool incoming)
```

Parameter|Description
---|---
NetworkManager.MessageType **`type`**
bool **`incoming`**

### struct `EntityPositionInfo`
```csharp
public struct EntityPositionInfo
```

#### public `EntityPositionInfo`
```csharp
public EntityPositionInfo(string netId, Vec2 position, Vec2 velocity)
```

Parameter|Description
---|---
string **`netId`**
Vec2 **`position`**
Vec2 **`velocity`**

## Constructors
### public `Server`
```csharp
public Server(NetworkManager manager)
```

Parameter|Description
---|---
NetworkManager **`manager`**

## Methods
### void `Start`
```csharp
public void Start()
```

### void `Listen`
```csharp
void Listen()
```

### void `Broadcast`
```csharp
public void Broadcast(Message message)
```

Parameter|Description
---|---
Message **`message`**

### void `SendToOne`
```csharp
public void SendToOne(Message message, IPEndPoint ip)
```

Parameter|Description
---|---
Message **`message`**
IPEndPoint **`ip`**

### Message `ParseIncomingMessage`
```csharp
public static Message ParseIncomingMessage(byte[] bytes)
```

Parameter|Description
---|---
byte[] **`bytes`**

### NetworkManager.MessageType `GetMessageType`
```csharp
public static NetworkManager.MessageType GetMessageType(byte[] bytes)
```

Parameter|Description
---|---
byte[] **`bytes`**

### byte[] `MessageTypeToBytes`
```csharp
public static byte[] MessageTypeToBytes(NetworkManager.MessageType type)
```

Parameter|Description
---|---
NetworkManager.MessageType **`type`**

### byte[] `BuildMessageBytes`
```csharp
public static byte[] BuildMessageBytes(NetworkManager.MessageType type, byte[] data)
```

Parameter|Description
---|---
NetworkManager.MessageType **`type`**
byte[] **`data`**

### byte[] `BuildMessageBytes`
```csharp
public static byte[] BuildMessageBytes(NetworkManager.MessageType type)
```

Parameter|Description
---|---
NetworkManager.MessageType **`type`**

### bool `ByteArrayStartsWith`
```csharp
public static bool ByteArrayStartsWith(byte[] arr, byte[] prefix)
```

Parameter|Description
---|---
byte[] **`arr`**
byte[] **`prefix`**

