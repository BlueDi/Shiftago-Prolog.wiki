To calculate the play desired by the computer is used the predicate `get_move`:
```prolog
get_move(+NPlayers, +Difficulty, +Player, +Board, +BoardSize, -Cardinal, -Position)
```
* `NPlayers` - Number of players in the match;
* `Difficulty` - Difficulty level of the Computer;
* `Player` - Player who is placing the piece;
* `Board` - Current board;
* `BoardSize` - Board size;
* `Cardinal` - Side of the board where the piece will be placed.
* `Position`- Position on the side of the board where the part will be placed.

If `Difficulty` is _easy_, the play will be random, that is, a valid `Cardinal` and `Position` will be calculated that belong to the list of valid plays.

If `Difficulty` is _hard_, the play will be the one that generates the board with the highest value.