## LDtk Data Properties
All of the data of an LDtk Project is deserialized from `JSON` format into many structs. In addition to the data fields, there are also some extra utility properties to provide a smoother experience.  

The fields in the data and definitions are named exactly as they are in the LDtk [JSON_DOC](https://github.com/deepnight/ldtk/blob/master/JSON_DOC.md) (despite the standard C# field naming conventions) to retain consistency with the original value names.

Utilize `LDtkLevelBuilder.OnLevelBuilt` static event to get the built level's data, which allows access to all of the other data associated:

| `LDtkDataLevel` Properties   | Return Type           | Summary 
|------------------------------|-----------------------|-|
| `BgColor`                    | `Color`               | The color of the `__bgColor`.
| `PxSize`                     | `Vector2Int`          | Size of the level in pixels.
| `WorldCoord`                 | `Vector2Int`          | World coordinate in pixels.
| `GetLevelBounds(int)`        | `Bounds`              | Input pixels per unit. Return world-space bounds of the level.

| `LDtkDataProject` Properties | Return Type           | Summary 
|------------------------------|-----------------------|-|
| `BgColor`                    | `Color`               | The color of the `bgColor`.
| `DefaultLevelBgColor`        | `Color`               | The color of the `defaultLevelBgColor`.
| `DefaultPivot`               | `Vector2`             | A Vector2 of `defaultPivotX` and `defaultPivotY`.
| `WorldGridSize`              | `Vector2Int`          | A Vector2Int of the `worldGridWidth` and `worldGridHeight`.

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

| `LDtkDataTile` Properties | Return Type  | Summary 
|-------------------------- |--------------|-|
| `FlipX`                   | `bool`       | Returns if the tile is flipped horizontally.
| `FlipY`                   | `bool`       | Returns if the tile is flipped vertically.
| `LayerPixelPosition`      | `Vector2Int` | Pixel coordinates of the tile in the layer.
| `SourcePixelPosition`     | `Vector2Int` | Pixel coordinates of the tile in the tileset.
| `AutoLayerRuleID`         | `int`        | AutoLayer tiles only. The Rule ID.
| `AutoLayerCoordID`        | `int`        | AutoLayer tiles only. The Coord ID.
| `TileLayerCoordId`        | `int`        | TileLayer tiles only. The Tile Coord ID.

| `LDtkDataEntity` Properties | Return Type            | Summary 
|-----------------------------|------------------------|-|
| `Definition`                | `LDtkDefinitionEntity` | Reference of the Entity definition.

| `LDtkDataEntityTile` Properties | Return Type             | Summary 
|---------------------------------|-------------------------|-|
| `Definition`                    | `LDtkDefinitionTileset` | Reference to the Tileset definition being used by this entity tile.
| `SourceRect`                    | `Rect`                  | The rectangle that refers to the tile in the tileset image.

| `LDtkDataField` Properties | Return Type           | Summary 
|----------------------------|-----------------------|-|
| `Definition`               | `LDtkDefinitionField` | Reference of the Field definition.

| `LDtkDefinitionLayer` Properties | Return Type             | Summary 
|----------------------------------|-------------------------|-|
| `AutoSourceLayerDefinition`      | `LDtkDefinitionLayer`   | Reference of the IntGrid Layer defintion using this auto tile layer(?, TBD)
| `AutoTilesetDefinition`          | `DtkDefinitionTileset`  | Reference of the Tileset definition being used by this auto-layer rules.
| `TileLayerDefinition`            | `LDtkDefinitionTileset` | Reference of the Tileset definition being used by this tile layer.

| `LDtkDefinitionIntGridValue` Properties | Return Type | Summary 
|-----------------------------------------|-------------|-|
| `Color`                                 | `Color`     | The color of the IntGridValue.

| `LDtkDefinitionEnum` Properties | Return Type             | Summary 
|---------------------------------|-------------------------|-|
| `IconTileset`                   | `LDtkDefinitionTileset` | Reference of the tileset definition that this enum definition uses.

| `LDtkDefinitionEnumValue` Properties | Return Type | Summary 
|--------------------------------------|-------------|-|
| `SourceRect`                         | `Rect`      | The rectangle of the tile for the enum definition's tileset.