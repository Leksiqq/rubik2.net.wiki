# Класс Calculator

Основной класс, предоставляющий методы.

### Методы

- `public static void Move(State state, Move move)` - изменяет текущее состояние `state` под воздействием движения `move`. Если `state.Completeness == Completeness.Incomplete`, возбуждается исключение `InvalidOperationException` с `HResult == 7`. Если `state.Completeness == Completeness.Wrong`, возбуждается исключение `InvalidOperationException` с `HResult == 8`.
- `public static Tuple<List<Move>, State> Solve(State source, State? target = null)` - возвращает комплект из списка движений, необходимых для перехода из начального состояния `source` в конечное состояние `target`, если этот аргумент не равен `null`, либо в ближайшее собранное состояние. Если `source.Completeness == Completeness.Incomplete`, возбуждается исключение `InvalidOperationException` с `HResult == 2`. Если `source.Completeness == Completeness.Wrong`, возбуждается исключение `InvalidOperationException` с `HResult == 3`. Если `target.Completeness == Completeness.Incomplete`, возбуждается исключение `InvalidOperationException` с `HResult == 5`. Если `source.Completeness == Completeness.Wrong`, возбуждается исключение `InvalidOperationException` с `HResult == 6`. Если решения нет, возбуждается исключение `InvalidOperationException` с `HResult == 4`.

**Начало:** ([Обзор](Обзор)) **Дальше:** ([Color](Color-ru))