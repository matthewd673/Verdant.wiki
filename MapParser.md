**Namespace:** IsoEngine

# class `MapParser`
```csharp
public class MapParser
```

**Navigate**
- [Constructors](#constructors)
- [Methods](#methods)

## Constructors
### public `MapParser`
```csharp
public MapParser()
```

### public `MapParser`
```csharp
public MapParser(int tileWidth, int tileHeight)
```

Parameter|Description
---|---
int **`tileWidth`**
int **`tileHeight`**

## Methods
### char[,] `Parse`
```csharp
public static char[,] Parse(string data)
```


Given the contents of a MapTools map file, returns a 2D array of characters to be further parsed into Entities.


**Returns:** A 2D array of the map characters.

Parameter|Description
---|---
string **`data`** | The data of the map file.

### void `DefineBuildAction`
```csharp
public void DefineBuildAction(char tileChar, Action<int, int> buildAction)
```

Parameter|Description
---|---
char **`tileChar`**
Action<int, int> **`buildAction`**

### void `RemoveBuildAction`
```csharp
public void RemoveBuildAction(char tileChar)
```

Parameter|Description
---|---
char **`tileChar`**

### void `ClearBuildActions`
```csharp
public void ClearBuildActions()
```

### void `BuildMap`
```csharp
public void BuildMap(char[,] mapData)
```

Parameter|Description
---|---
char[,] **`mapData`**

