**Namespace:** Verdant.Networking

# class `NetworkManager`
```csharp
public class NetworkManager : EntityManager
```

**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|NetworkEntityTypes||
|ConnectedClients||
|BytesRecieved||
|BytesSent||
|HasConnection||
## Methods
### void `StartServer`
```csharp
public void StartServer()
```

### void `StartClient`
```csharp
public void StartClient(string ip)
```

Parameter|Description
---|---
string **`ip`**

### void `AddNetworkEntity`
```csharp
public void AddNetworkEntity<TNetworkEntity>(TNetworkEntity e) where TNetworkEntity : NetworkEntity
```

Type Parameter|Description
---|---
**`TNetworkEntity`**

Parameter|Description
---|---
TNetworkEntity **`e`**

### void `SetNetworkEntityType`
```csharp
void SetNetworkEntityType(NetworkEntity e)
```

Parameter|Description
---|---
NetworkEntity **`e`**

### Type `GetNetworkEntityType`
```csharp
Type GetNetworkEntityType(NetworkEntity e)
```

Parameter|Description
---|---
NetworkEntity **`e`**

### void `SendMessage`
```csharp
void SendMessage(Server.Message message)
```

Parameter|Description
---|---
Server.Message **`message`**

### byte[] `SerializeNetworkEntity`
```csharp
public byte[] SerializeNetworkEntity(NetworkEntity e)
```

Parameter|Description
---|---
NetworkEntity **`e`**

### NetworkEntity `DeserializeNetworkEntity`
```csharp
public NetworkEntity DeserializeNetworkEntity(byte[] array)
```

Parameter|Description
---|---
byte[] **`array`**

### void `RecieveNetworkEntityPosition`
```csharp
internal void RecieveNetworkEntityPosition(Server.EntityPositionInfo info)
```

Parameter|Description
---|---
Server.EntityPositionInfo **`info`**

### void `SendNetworkEntityPosition`
```csharp
public void SendNetworkEntityPosition(string netId, Vec2 pos, Vec2 vel)
```

Parameter|Description
---|---
string **`netId`**
Vec2 **`pos`**
Vec2 **`vel`**

### NetworkEntity `ProcessIncomingEntity`
```csharp
public virtual NetworkEntity ProcessIncomingEntity(NetworkEntity e)
```

Parameter|Description
---|---
NetworkEntity **`e`**

### void `UpdateList`
```csharp
protected override void UpdateList(List<Entity> updateList)
```

Parameter|Description
---|---
List<Entity> **`updateList`**

### void `OnServerClientConnected`
```csharp
public virtual void OnServerClientConnected()
```

### void `OnClientConnectionConfirmed`
```csharp
public virtual void OnClientConnectionConfirmed()
```

