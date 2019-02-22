The challenge was to create a __board game__ for __two players__ using the __Prolog__ programming language, which would support three modes of use: _Human vs. Human_, _Human vs. Computer_, and _Computer vs. Computer_.

The game chosen was Shiftago, a game in which the goal is to make a horizontal, vertical, or diagonal line along the board. It is only possible to add pieces to the board by its edges, and it is not possible to add pieces to already full lines. In the original game, it is possible to have up to 4 players in a match, so it was decided to implement the game modes with __up to 4 players__, but __only the first player is human__.

This game has a square board format, so we used a square matrix representation for the board; in Prolog, a list of lists, in which all lists have the same length.

The game runs in an infinite loop until a winner is found or there are no more possible moves. During the loop, the players' turns take place, where each player alternately places a piece in a valid position on the board.

For a Human player's turn, the user input is requested from the position where they want to place the piece.

For the turn of a player, Computer has calculated a position where the piece will be placed. The computer player has two levels of difficulty: easy and hard.

In easy mode, the part is placed in a valid random position.

In hard mode, the piece is placed in the best position for the player. The best position will take into account the number of pairs in the board, horizontally and vertically, after placing the piece, and the number of pieces that are around each piece of the player. This calculation is made for the player and for the enemies, and the value of the board is the difference between these two values. If the board has a winner after placing the piece, the calculation will not be made and priority is given to this movement.