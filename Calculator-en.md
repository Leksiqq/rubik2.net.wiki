**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Calculator class

The main class that provides methods.

### Methods

- `public static void Move(State state, Move move)` - changes the current state `state` under the influence of the `move` movement. If `state.Completeness == Completeness.Incomplete`, an `InvalidOperationException` is thrown with `HResult == 7`. If `state.Completeness == Completeness.Wrong`, an `InvalidOperationException` is thrown with `HResult == 8`.
- `public static Tuple<List<Move>, State> Solve(State source, State? target = null)` - returns a set of the list of moves required to move from the initial state `source` to the final state `target`, if this argument is not `null`, or to the nearest collected state. If `source.Completeness == Completeness.Incomplete`, an `InvalidOperationException` is thrown with `HResult == 2`. If `source.Completeness == Completeness.Wrong`, an `InvalidOperationException` is thrown with `HResult == 3`. If `target.Completeness == Completeness.Incomplete`, an `InvalidOperationException` is thrown with `HResult == 5`. If `source.Completeness == Completeness.Wrong`, an `InvalidOperationException` is thrown with `HResult == 6`. If there is no solution, an `InvalidOperationException` is thrown with `HResult == 4`.

**Start:** ([Review](Review)) **Next:** ([Color](Color-en))