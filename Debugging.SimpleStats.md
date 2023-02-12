**Namespace:** Verdant.Debugging

# class `SimpleStats`
```csharp
public static class SimpleStats
```


Display metrics about the current Scene and custom state information.


**Navigate**
- [Properties](#properties)
- [Methods](#methods)

## Properties
|Property|Description|
|---|---|
|TextColor|The text color stats will be written in.|
|BackgroundColor|The color of the background behind stats text.|
|Show|Determines if SimpleStats should be rendered.|
## Methods
### void `Draw`
```csharp
public static void Draw(Scene scene, SpriteBatch spriteBatch, SpriteFont font)
```


Draw the SimpleStats output.


Parameter|Description
---|---
Scene **`scene`** | The current scene.
SpriteBatch **`spriteBatch`** | The SpriteBatch to render with.
SpriteFont **`font`** | The font to render with.

### void `WriteToScreen`
```csharp
private static void WriteToScreen(string text, SpriteBatch spriteBatch, SpriteFont font)
```

Parameter|Description
---|---
string **`text`**
SpriteBatch **`spriteBatch`**
SpriteFont **`font`**

### void `UpdateField`
```csharp
public static void UpdateField(string fieldName, object value)
```


Update the value of a custom field on the SimpleStats output. If the field has not been referenced before, it will be created.


Parameter|Description
---|---
string **`fieldName`** | The name of the field. Updating a field of the same name will overwrite the old value.
object **`value`** | The value of the field to be output.

