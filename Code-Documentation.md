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

To achieve its purpose effectively, this module and its associated methods use the following public static variables:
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

Note that to change the UI to accommodate the different board sizes, you would have to create a new board background to be rendered by the visual components of the program.

### <a name="DisplayBoard"></a> DisplayBoard Module
This module is responsible for handling the visual display, and the handling of events during a Connect2<sup>2</sup> game. This module uses the Board module to display its state on the screen.

Some important methods of this class include:
 - **render**: This method is responsible for visually representing changes to the Board after each player's move.
 - **tick**: This method is responsible for detecting each user's actions. Specifically, it tracks each mouse click and mutates the board accordingly if the click was in the correct region.

#### Mutation
In the top of the module file, you can see many global variables with values as tuples. Each one of these variables represents a color. So, to change the color of a certain feature, you can simply follow the next example.

- Example: If you change the line `DARKGREY = (50, 50, 50)` to `DARKGREY = (150, 50, 50)`, you would change the color of the first player's tokens from dark grey to dark red.

### <a name="State"></a> State Module
The state module is used as a storage for different game states. We can define a `State` as the screen the user is supposed to be presented with at each stage of gameplay. For example, when a user clicks from the start menu into Connect2<sup>2</sup> gameplay, the `State` has changed.

This module contains no methods, only public static variables that represent each State the game can be in.

The available states are as follows:

`Menu = 1`

`Option = 2`

`Game = 3`

`End = 4`

#### Mutation
Mutating this module will result in a new screen to be potentially added to the game. For example, by writing the line `CustomScreen = 5`, we have a new state for our program. We can then use the `Menu` module to decide on what to do while in this state.

### <a name="Menu"></a> Menu Module

This module is responsible for handling different states for the program and adjusting the UI according to each state. Essentially, this module is responsible for showing the users what they need to see when they need to see it.

This module uses several important methods to play its role correctly. Some of the methods are: 

 - **on_click**: Given a mouse press event, this method determines which component of the screen was pressed depending on what state, thus screen, the program is currently using.

- **render**: This method is responsible for showing the users what they are expected to see based on the state of the program.

#### Mutation
Mutating existing code in this module would result in a change of the UI for one or more screens of the game. The recommended way to mutate this module is by creating a new state (refer to the State module), and then building each component on that state's screen on the Menu module.

### <a name="Button"></a> Button Module

The button module presents a defined template that all buttons in the program follow. Objects of this class are buttons that a user can click on for a certain result.

Important methods of this module are:

 - **draw**: This method is responsible for displaying the button on the screen.

 - **is_hover**: Returns true if the mouse is hovering over the button.

#### Mutation
Mutating this module results in the changes being implemented to all other buttons in the program. One example of a change could be using a custom font for the buttons. To change fonts, we look at the line `font=pygame.font.Font("./Assets/joystix_monospace.ttf",self.fontsize)`, we can then change the URL to the location of any custom font we want. So, changing that line of code to `font=pygame.font.Font("./Assets/custom_font.ttf",self.fontsize)` changes the font for all buttons from Joystix_monospace to custom_font.

### <a name="Game"></a> Game Module

This module is the main module of the program. It either directly or indirectly uses all the modules mentioned above. 

As the main module, it contains some crucial methods for the program to run at all.

- **run_game**: This method continuously runs and is responsible for running the game. Once the game is over, this method terminates.

- **tick**: Responsible for animations, such as the moving background in the start menu.

- **render**: Uses the Menu module to respond to changes in the state of the program.

#### Mutation
There are many changes and customization that could be made to this module. For example, we can change the size of the display screen. By taking the line `self.width,self.height=800,600` and modifying it to `self.width,self.height=x,y` where `x` is the desired width, and `y` is the desired height of the screen.