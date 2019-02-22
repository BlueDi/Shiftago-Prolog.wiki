The game ends with a winner or when there are no more possible moves. Thus, to determine the winner is used the predicate `winner`:
```prolog
winner(+Board, -Winner)
```
* `Board` - Current board.
* `Winner` - Player who fulfills a victory condition.

The winner predicate uses the winner_lines, winner_column, winner_diagonal, predicates to determine if players meet one of the winning conditions, ie whether there is a vertical, horizontal, or diagonal line of pieces with enough pieces to win.

If there is no winner, the game may end because there are no more possible moves. To verify this situation it is checked whether there are no longer 'and' characters in the tray through the predicate `check_no_moves`:
```prolog
check_no_moves(+Board)
```
* `Board` - Board to check if there are still moves.