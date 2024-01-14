# Класс State

Определяет моментальное состояние кубика.

### Свойства

- `public Color this[int index] { get; set; }` - индексатор для чтения и записи цвета клетки. `index` может иметь значения от 0 до 23. Клетки пронумерованы в следующем порядке. Клетки 0, 1 - верхний ряд `Front`; клетки 2, 3 - нижний ряд `Front`. Затем поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 4-7 - клетки `Bottom` в полученном положении; поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 8-11 клетки `Back` в полученном положении;  поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 12-15 - клетки `Top` в полученном положении; поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 16-19 - клетки `Right`, клетки 20-23 - клетки `Left`. Если `index` вне диапазона, возбуждается исключение `IndexOutOfRange` с `HResult == 1` и `Data["index"] == index`.
- `public Completeness Completeness { get; }` - возвращает полноту и правильность текущей раскраски.

### Пример

Здесь рассматриваем собранный кубик, `Front` выбираем `White`, `Bottom` - `Red`. По двум граням кубик ориентирован однозначно. 

|![front](https://github.com/Leksiqq/rubik2.net/assets/103742789/3d94bfcf-ad31-4948-8a34-daf5b4365375)|![bottom](https://github.com/Leksiqq/rubik2.net/assets/103742789/375f3bdd-1b21-4d95-9790-bd077cac271a)|![back](https://github.com/Leksiqq/rubik2.net/assets/103742789/79b16838-9cf9-4be4-9eea-67e190eb0633)|![top](https://github.com/Leksiqq/rubik2.net/assets/103742789/d2b59592-d220-4cee-a63c-ffa8a6c2ea64)|![right](https://github.com/Leksiqq/rubik2.net/assets/103742789/234246e4-5c2f-4739-b229-b19f92210c51)|![left](https://github.com/Leksiqq/rubik2.net/assets/103742789/626a4877-6887-4427-ab61-b7ccbca7c47d)|
|---|---|---|---|---|---|
|`Front`|`Bottom`|`Back`|`Top`|`Right`|`Left`|

Для разобранного или/и по-другому ориентированного кубика алгоритм нумерации такой же. То есть номера соответствуют не конкретной клетке кубика, а клетке, расположенной в пространстве на данном месте при выбранной ориентации.


|![front1](https://github.com/Leksiqq/rubik2.net/assets/103742789/a3721c24-2bae-42ae-9065-a16c6e781405)|![bottom1](https://github.com/Leksiqq/rubik2.net/assets/103742789/29c7f228-7509-4b24-bfe8-1f2171eba2ff)|![back1](https://github.com/Leksiqq/rubik2.net/assets/103742789/08d51a19-978f-431c-9ded-3a7cb61ecca1)|![top1](https://github.com/Leksiqq/rubik2.net/assets/103742789/4e4309f8-7542-4ed4-90dd-11c5957e6268)|![right1](https://github.com/Leksiqq/rubik2.net/assets/103742789/102c818c-1fd3-4be4-9000-4c7f0d3af3be)|![left1](https://github.com/Leksiqq/rubik2.net/assets/103742789/6d7c9c0b-7e4a-40b0-b479-81053f9c0fe8)|
|---|---|---|---|---|---|
|`Front`|`Bottom`|`Back`|`Top`|`Right`|`Left`|


**Раньше:** ([Spin](Spin-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([Демо:Rubik2Console](Демо-Rubik2Console))