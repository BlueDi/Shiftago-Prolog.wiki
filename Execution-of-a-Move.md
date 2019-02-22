For each move, it is necessary to determine if the player in this turn is Human or Computer and if it is Computer choose the move according to the level of difficulty.

Thus, the `process_turn` predicate is first used to choose the position where to place the piece for the right player:
`process_turn(+GameMode, +NPlayers, +Difficulty, +Player, +Board, +BoardSize, -Cardinal, -Position)`
* `GameMode` - Game mode that was chosen at the beginning `[hh, hc, cc]`;
* `NPlayers` - Number of players in the game;
* `Difficulty` - Computer's difficulty;
* `Player` - Current Player;
* `Board` - Current Board;
* `BoardSize` - Board size, for checks and display;
* `Cardinal` - Side of the edge where the piece will be placed;
* `Position` - Position where the piece is to be placed;

After calculating the position where the piece will be placed, the `place_piece` predicate is used to place it on the board:
`place_piece(+Board, +Player, +Cardinal, +Position, -NewBoard)`
* `Board` - Current board;
* `Player` - Player who is placing the piece;
* `Cardinal` - Represents the side of the board edge where the piece will be placed;
* `Position` Position on this side, where the position is counted from top to bottom and from left to right;
* `NewBoard` - Tray with new piece placed.

This predicate verifies whether Cardinal and Position are valid and if they are put the piece. Once placed, the piece checks to see if NewBoard is valid.