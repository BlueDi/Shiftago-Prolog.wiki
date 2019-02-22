The game status is stored in a list of lists, and the list has 7 lists that represent the lines of the board. They form a 7x7 board.

## Initial Board
The starting position is a list of lists with free positions.

In our game, a free position is represented by `e`, of `empty`.

![Initial Board](https://user-images.githubusercontent.com/9451036/53270118-b7764100-36e2-11e9-8fe7-a5ef69c2df14.png)

## Intermediate Board
An intermediate position will already have parts in the lists.

#### Example of an intermediate tray and the representation:

![Intermediate Board](https://user-images.githubusercontent.com/9451036/53270227-0de37f80-36e3-11e9-840f-62be7d6d2a93.png)

## Final Board
The game may end up in an intermediate position, however, the last ending position will be the full list of lists on which there may or may not be a winner.

#### Examples of winning games p2:

![Final Board Vertical](https://user-images.githubusercontent.com/9451036/53270298-471bef80-36e3-11e9-8dfa-11ce69e11c78.png)

![Final Board Horizontal](https://user-images.githubusercontent.com/9451036/53270359-77fc2480-36e3-11e9-92ef-665915ebf83a.png)

#### Game without a winner:

![Final Board without a Winner](https://user-images.githubusercontent.com/9451036/53270461-af6ad100-36e3-11e9-955a-d53af2d55888.png)