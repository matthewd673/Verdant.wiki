**Namespace:** Verdant.Networking

# class `Client`
```csharp
internal class Client
```

**Navigate**
- [Properties](#properties)
- [Constructors](#constructors)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|BytesRecieved||
|BytesSent||
|ConnectionConfirmed||
## Constructors
### public `Client`
```csharp
public Client(NetworkManager manager)
```

Parameter|Description
---|---
NetworkManager **`manager`**

## Methods
### void `Connect`
```csharp
public void Connect(string ip)
```

Parameter|Description
---|---
string **`ip`**

### void `Join`
```csharp
void Join()
```

### void `Send`
```csharp
public void Send(Server.Message message)
```

Parameter|Description
---|---
Server.Message **`message`**

