All of the data of an LDtk Project is deserialized from `JSON` format into many data classes. In addition to the data fields, there are also some extra utility properties and methods to provide more contextual Unity functionality.

The fields in the data and definitions are based on the LDtk Json Schema converted to C#.

Utilize `LDtkLevelBuilder.OnLevelBuilt` static event to get the built level's data, which allows access to all of the other data associated.

[`LDtkDataLevel`]()
[`LDtkDataProject`]()
[`LDtkDataLayer`]()
[`LDtkDataTile`]()
[`LDtkDataEntity`]()
[`LDtkDataEntityTile`]()
[`LDtkDataField`]()
[`LDtkDefinitionLayer`]()
[`LDtkDefinitionIntGridValue`]()
[`LDtkDefinitionEnum`]()
[`LDtkDefinitionEnumValue`]()