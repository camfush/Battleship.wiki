###  DeploymentController.vb

- The DeploymentController controls the players actions
during the deployment phase.

###  DiscoveryController.vb

- The battle phase is handled by the DiscoveryController.

###  EndingGameController.vb

-  The EndingGameController is responsible for managing the interactions at the end of a game.

###  GameController.vb

- The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

###  GameLogic.vb

- The GameLogic module has functions for basic game functionality.

###  GameResources.vb

- GameResources loads basic resources required by the game, such as fonts, images and sounds.

###  GameState.vb

- The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

###  HighScoreController.vb

- Controls displaying and collecting high score data.

###  MenuController.vb

- The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

###  UtilityFunctions.vb

- This includes a number of utility methods for
drawing and interacting with the Mouse.

***
## Within the "Model" folder

###  AIHardPlayer.vb
- This handles the interaction and behaviour for the AI in hard mode. It will have small advantages that make it more difficult to play against. 

###  AIMediumPlayer.vb
- This handles the interaction and behaviour for the AI in medium mode. It will try and destroy a ship if it has found one of it's tiles. 

###  AIPlayer.vb
- This handles the interaction and behaviour for the standard AI. It randomly shoots at tiles with no real method. 