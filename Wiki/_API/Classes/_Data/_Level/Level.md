| Properties | Return Type | Description |
|---|---|---|
| `UnityBgColor` | [Color](https://docs.unity3d.com/ScriptReference/Color.html) | Color of the level's `__bgColor`
| `UnityPxSize` | [Vector2Int](https://docs.unity3d.com/ScriptReference/Vector2Int.html) | Size of the level in pixels
| `UnityWorldCoord` | [Vector2Int](https://docs.unity3d.com/ScriptReference/Vector2Int.html) | LDtk world coordinate in pixels

| Public Methods | Return Type | Description |
|---|---|---|
| `UnitySceneSpaceCoord` | [Vector2](https://docs.unity3d.com/ScriptReference/Vector2.html) | Returns the scene-space position of the level (Origin of layer is bottom-left based)
| `UnitySceneSpaceBounds` | [Rect](https://docs.unity3d.com/ScriptReference/Rect.html) | Returns the scene-space bounds of the level

| Static Methods | Return Type | Description |
|---|---|---|
| `FromJson` | [[Level]] | Returns a deserialized json level. Use for `.ldtkl` files


