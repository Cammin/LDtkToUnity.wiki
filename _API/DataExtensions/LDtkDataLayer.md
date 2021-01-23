| `LDtkDataLayer` Properties | Return Type            | Summary 
|----------------------------|------------------------|-|
| `Definition`               | `LDtkDefinitionLayer`  | Reference to the Layer definition.
| `TilesetDefinition`        | `LDtkDefinitionTileset`| Reference to the Tileset definition, if exists.
| `LevelReference`           | `LDtkDataLevel`        | Reference to the level containing this layer instance.
| `IsIntGridLayer`           | `bool`                 | Returns true if the layer is an IntGrid Layer.
| `IsAutoTilesLayer`         | `bool`                 | Returns true if the layer is an AutoTiles Layer.
| `IsGridTilesLayer`         | `bool`                 | Returns true if the layer is a GridTiles Layer.
| `IsEntityInstancesLayer`   | `bool`                 | Returns true if the layer is an EntityInstance Layer.
| `CellSize`                 | `Vector2Int`           | Returns the world-space size of the layer.
| `PxTotalOffset`            | `Vector2Int`           | Returns the total layer pixel offset, including both instance and definition offsets.
| `PxOffset`                 | `Vector2Int`           | Returns the offset in pixels to render this layer.
| `LayerUnitBounds`          | `Bounds`               | Returns the world-space bounds of the layer.