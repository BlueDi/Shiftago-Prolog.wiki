In all states, it is possible to calculate a value for the board. This value will represent how good this board is for the player, so the higher the value of the board, the better the play for the player.

To calculate the value of the board, the predicate value is used:
```prolog
value(+NPlayers, +Player, +Board, -Value)
```
* `NPlayers` - Number of players in the match.
* `Player` - Player who is placing the piece.
* `Board` - Current board.
* `Value` - Value representing the Board for the Player Player.

This predicate will calculate the difference between the value of the board for the player and for the opponents. In case there is a winner on the board, this board will have a value of 1000, hard-coded, which is considered a big value and is, therefore, a priority if the player is the winner to win, and it is important to avoid if the winner is the opponent. If the board does not have a winner, 3 parameters will be calculated, both for the player and the opponent, to determine the value of the board: `count_pairs_inlines`, `count_pairs_incolumns`, and `count_around_player`.
```prolog
count_pairs_inlines(+Player, +Board, -Value)
```
* `Player` - Player who is placing the piece.
* `Board` - Current board.
* `Value` - Number of horizontal pairs of Player parts on the Board.
    * p1-p1-1 pair;
    * p1-p1-p1-2 pairs;
    * p1-e-p1-p1-p1-e-p1-2 pairs.

```prolog
count_pairs_incolumns(+Player, +Board, -Value)
```
* `Board` - Current board.
* `Value` - Number of vertical pairs of Player parts on the Board. The counting method is the same as count_pairs_inlines but vertically.

```prolog
count_around_player(+Player, +Board, -Value)
```
* `Player` - Player who is placing the piece.
* `Board` - Current board.
* `Value` - Number of player's pieces in 3x3 squares, ie around a piece.
    ```
    p1-p1-p1
    p1-p1-p1 - Value 9;
    p1-p1-p1
    ```
    ```
    e-p1-e
    e-p1-e - Value 4;
    p1-e-p1
    ```