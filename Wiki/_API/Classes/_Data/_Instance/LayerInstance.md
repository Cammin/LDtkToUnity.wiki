| Properties | Return Type | Description |
|---|---|---|
| `Definition` | [[LayerDefinition]]]  | Reference of this instance's definition
| `TilesetDefinition` | [[TilesetDefinition]] | Reference of this instance's Tileset definition, if exists.
| `LevelReference` | [[Level]] | Reference to the level containing this layer instance.
| `IsIntGridLayer` | [bool](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool) | Returns true if this layer instance is an IntGrid layer.
| `IsAutoTilesLayer` | [bool](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool) | Returns true if this layer instance is an AutoTiles layer.
| `IsGridTilesLayer` | [bool](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool) | Returns true if this layer instance is an GridTiles layer.
| `IsEntityInstancesLayer` | [bool](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool) | Returns true if this layer instance is an EntityInstances layer.
| `UnityCellSize` | [Vector2Int](https://docs.unity3d.com/ScriptReference/Vector2Int.html) | Returns the world-space size of the layer.
| `UnityPxTotalOffset` | [Vector2Int](https://docs.unity3d.com/ScriptReference/Vector2Int.html) | Returns the total layer pixel offset, including both instance and definition offsets.
| `UnityPxOffset` | [Vector2Int](https://docs.unity3d.com/ScriptReference/Vector2Int.html) | Returns the offset in pixels to render this layer.

| Public Methods | Return Type | Description |
|---|---|---|
| `UnityWorldPosition` | [Vector2](https://docs.unity3d.com/ScriptReference/Vector2.html) | Returns the scene-space position of the layer (Origin of layer is bottom-left based)
