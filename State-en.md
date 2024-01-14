**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# State class

Determines the instant state of the cube.

### Properties

- `public Color this[int index] { get; set; }` - indexer for reading and writing cell color. `index` can have values from 0 to 23. The cells are numbered in the following order. Cells 0, 1 - top row `Front`; cells 2, 3 - bottom row `Front`. Then we rotate the `RightLeft` projection clockwise, cells 4-7 are `Bottom` cells in the resulting position; rotate the `RightLeft` projection clockwise, cells 8-11 of the `Back` cell in the resulting position; rotate the `RightLeft` projection clockwise, cells 12-15 - `Top` cells in the resulting position; rotate the `RightLeft` projection clockwise, cells 16-19 - `Right` cells, cells 20-23 - `Left` cells. If `index` is out of range, an `IndexOutOfRange` exception is raised with `HResult == 1` and `Data["index"] == index`.
- `public Completeness Completeness { get; }` - returns the completeness and correctness of the current coloring.

### Example

Here we look at the assembled cube, `Front` select `White`, `Bottom` - `Red`. The cube is uniquely oriented along two faces. 

|![front](https://github.com/Leksiqq/rubik2.net/assets/103742789/3d94bfcf-ad31-4948-8a34-daf5b4365375)|![bottom](https://github.com/Leksiqq/rubik2.net/assets/103742789/375f3bdd-1b21-4d95-9790-bd077cac271a)|![back](https://github.com/Leksiqq/rubik2.net/assets/103742789/79b16838-9cf9-4be4-9eea-67e190eb0633)|![top](https://github.com/Leksiqq/rubik2.net/assets/103742789/d2b59592-d220-4cee-a63c-ffa8a6c2ea64)|![right](https://github.com/Leksiqq/rubik2.net/assets/103742789/234246e4-5c2f-4739-b229-b19f92210c51)|![left](https://github.com/Leksiqq/rubik2.net/assets/103742789/626a4877-6887-4427-ab61-b7ccbca7c47d)|
|---|---|---|---|---|---|
|`Front`|`Bottom`|`Back`|`Top`|`Right`|`Left`|

For a disassembled and/or differently oriented cube, the numbering algorithm is the same. That is, the numbers do not correspond to a specific cell of the cube, but to a cell located in space at a given location at the selected orientation.

|![front1](https://github.com/Leksiqq/rubik2.net/assets/103742789/a3721c24-2bae-42ae-9065-a16c6e781405)|![bottom1](https://github.com/Leksiqq/rubik2.net/assets/103742789/29c7f228-7509-4b24-bfe8-1f2171eba2ff)|![back1](https://github.com/Leksiqq/rubik2.net/assets/103742789/08d51a19-978f-431c-9ded-3a7cb61ecca1)|![top1](https://github.com/Leksiqq/rubik2.net/assets/103742789/4e4309f8-7542-4ed4-90dd-11c5957e6268)|![right1](https://github.com/Leksiqq/rubik2.net/assets/103742789/102c818c-1fd3-4be4-9000-4c7f0d3af3be)|![left1](https://github.com/Leksiqq/rubik2.net/assets/103742789/6d7c9c0b-7e4a-40b0-b479-81053f9c0fe8)|
|---|---|---|---|---|---|
|`Front`|`Bottom`|`Back`|`Top`|`Right`|`Left`|

**Previously:** ([Spin](Spin-en)) **Start:** ([Review](Review)) **Next:** ([Demo:Rubik2Console](Demo-Rubik2Console))