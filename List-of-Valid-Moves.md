To get a list with all the possible moves for a given board is used [`get_moves(+Board, +Player, -AllMoves)`](https://github.com/BlueDi/Shiftago-Prolog/blob/dbd812d2c1037afeffdd304a575572b0f27c0a92/board.pl#L120)
* `Board` - Current Board;
* `Player` - Current Player;
* `AllMoves` - List all the players for the Player on this Board.

This predicate will return in `AllMoves` the list of possible moves for player `Player` to state `Board`. Each element in the `AllMoves` list is in the form of `Cardinal-Position`.