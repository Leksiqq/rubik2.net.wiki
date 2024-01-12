# Класс Calculator

Основной класс, предоставляющий методы.

### Методы

- `public static void Move(State state, Move move)` - изменяет текущее состояние `state` под воздействием движения `move`.
- `public static Tuple<List<Move>, State> Solve(State source, State? target = null)` - возвращает комплект из списка движений, необходимых для перехода из начального состояния `source` в конечное состояние `target`, если этот аргумент не равен `null`, либо в ближайшее собранное состояние.

**Начало:** ([Обзор](Обзор)) **Дальше:** ([Color](Color-ru))