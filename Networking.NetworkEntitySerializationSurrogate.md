**Namespace:** IsoEngine.Networking

# class `NetworkEntitySerializationSurrogate`
```csharp
internal class NetworkEntitySerializationSurrogate : ISerializationSurrogate
```

**Navigate**
- [Methods](#methods)

## Methods
### void `GetObjectData`
```csharp
void GetObjectDataISerializationSurrogate.(object obj, SerializationInfo info, StreamingContext context)
```

Parameter|Description
---|---
object **`obj`**
SerializationInfo **`info`**
StreamingContext **`context`**

### bool `IsSerializeType`
```csharp
bool IsSerializeType(Type type)
```

Parameter|Description
---|---
Type **`type`**

### object `SetObjectData`
```csharp
object SetObjectDataISerializationSurrogate.(object obj, SerializationInfo info, StreamingContext context, ISurrogateSelector selector)
```

Parameter|Description
---|---
object **`obj`**
SerializationInfo **`info`**
StreamingContext **`context`**
ISurrogateSelector **`selector`**

