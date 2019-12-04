# Code Documentation
<!-- Intro -->
Our repository contains many source code files, however, not all are used within the main program. Some code exists for testing purposes, and some code belongs to out of scope features we plan to implement in the future.
We included these additional files for you to get the chance to be a part of the process of the continued development of Connect 2<sup>2</sup>.

This document will only focus on fully implemented and in use modules.

## The Code Base
For our program to run, it uses the following source code files. Click the module name to be directed towards its associated documentation.
  - [`Board.py`](#Board)
  - [`DisplayBoard.py`](#DisplayBoard)
  - [`State.py`](#State)
  - [`Menu.py`](#Menu)
  - [`Button.py`](#Button)
  - [`Game.py`](#Game)

### <a name="Board"></a> Board Module
The board module acts as the brain of the program. It is responsible for keeping track of the state of the Connect 2<sup>2</sup> gameplay turn by turn.

In order to achieve its purpose effectively, this module and its associated methods use the following public static variables:
 - `P1` The string representation of the first player's token on the board.
 - `P2` The string representation of the second player's token on the board.
 - `EMPTY` The string representation of an empty spot on the board.

This module uses methods to mutate the state of the board, and update the game on any changes that have occurred using certain methods. Here are some:

 - **move**: Given a player token, and a column index, the board will try to place the player's token down the column at the provided index.

 - **find_winner**: Given a column index, this method outputs whether the topmost (most recently placed) token along the column would result in a victory of any player. The string representation of the winning player or no token is returned.

#### Mutation
If you would like to change the number of columns or rows of the board, you have to options:
1. Initialize a board with the parameters you want.
   - For example, initializing `board = Board(9,9)` would create a 9x9 board.

2. Change the default values of the constructor.
   - So, instead of the constructor being `__init__(self, length=6, width=7)` and creating a 6x7 board, you can edit the constructor to be `__init__(self, length=9, width=9)` to make the default size of the board 9x9.

Note that in order to change the UI to accommodate the different board sizes, you would have to create a new board background to be rendered by the visual components of the program.

### <a name="DisplayBoard"></a> DisplayBoard Module


### <a name="State"></a> State Module
### <a name="Menu"></a> Menu Module
### <a name="Button"></a> Button Module
### <a name="Game"></a> Game Module