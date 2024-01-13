# Класс State

Определяет моментальное состояние кубика.

### Свойства

- `public Color this[int index] { get; set; }` - индексатор для чтения и записи цвета клетки. `index` может иметь значения от 0 до 23. Клетки пронумерованы в следующем порядке. Клетки 0, 1 - верхний ряд `Front`; клетки 2, 3 - нижний ряд `Front`. Затем поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 4-7 - клетки `Bottom` в полученном положении; поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 8-11 клетки `Back` в полученном положении;  поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 12-15 - клетки `Top` в полученном положении; поворачиваем проекцию `RightLeft`  по часовой стрелке, клетки 16-19 - клетки `Right`, клетки 20-23 - клетки `Left`.
- `public Completeness Completeness { get; }` - возвращает полноту и правильность текущей раскраски.

### Примеры
![back](https://github.com/Leksiqq/rubik2.net/assets/103742789/79b16838-9cf9-4be4-9eea-67e190eb0633)
![bottom](https://github.com/Leksiqq/rubik2.net/assets/103742789/375f3bdd-1b21-4d95-9790-bd077cac271a)
![front](https://github.com/Leksiqq/rubik2.net/assets/103742789/3d94bfcf-ad31-4948-8a34-daf5b4365375)
![left](https://github.com/Leksiqq/rubik2.net/assets/103742789/626a4877-6887-4427-ab61-b7ccbca7c47d)
![right](https://github.com/Leksiqq/rubik2.net/assets/103742789/234246e4-5c2f-4739-b229-b19f92210c51)
![top](https://github.com/Leksiqq/rubik2.net/assets/103742789/d2b59592-d220-4cee-a63c-ffa8a6c2ea64)
