Empty spaces are represented by an `O`, separated by `-`. 

The pieces are represented by numerical symbols, `1`, `2`, `3`, `4`. 

Between each line, there is a line of `|` to better understand the change of line.

To view the board call `board(Board), display_board(Board).`.
1. `board(-Board)` will assign the default value of the empty board to the `Board` variable. 
2. `display_board(+Board)` will write to the console the board per line.

![Initial Board](https://user-images.githubusercontent.com/9451036/53270118-b7764100-36e2-11e9-8fe7-a5ef69c2df14.png)

The predicate [`display_board(+Board)`](https://github.com/BlueDi/Shiftago-Prolog/blob/dbd812d2c1037afeffdd304a575572b0f27c0a92/board.pl#L4) divides the different display steps. 
1. First sends to `display_board_line_pieces(+Line)` the line to be written to the console;
2. Then calls `display_board_line_nopieces(+Line)` to write a line of `|`;
3. Then call the remaining lines to be treated. In the case of the last line, there is no need to call a dividing line, nor to treat new lines.

The predicate [`display_board_line_pieces(+ListofPieces)`](https://github.com/BlueDi/Shiftago-Prolog/blob/dbd812d2c1037afeffdd304a575572b0f27c0a92/board.pl#L14) will write in the console the position symbol, which can be `O` in case it is a free position, `pX` in the case of having a player's piece, where X represents the player's number.

The predicate [`display_board_line_nopieces(+ListofPieces)`](https://github.com/BlueDi/Shiftago-Prolog/blob/dbd812d2c1037afeffdd304a575572b0f27c0a92/board.pl#L23) is similar to the `display_board_line_pieces()`, but does not write the position, just a divider.