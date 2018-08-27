_The following is a file and description of all of the .vb files that were contained within the initial project_

**_MAIN FILES_**
***
**UtilityFunctions:**
Screen elements styling and layout
Such as:
Element colours, and element width 

File also draws elements on the screen
Draws the background
Draws animations such as explosions and splashes

Also checks is a mouse is within a rectangle
***
**MenuController:**
Sets all of the menu elements, their codes and their text values

i.e. the start menu, it ability for each word to link to a specific functions

Example, contained within file is the a method to display settings menu
***
**HighScoreController:**
Saves game data to text file after completion of a round
***
**GameState:**
An enum that lists all of the possible states the game can be in, which the program used to display relevant visual information or run specific methods
***
**GameResources:**
Loads all game assets, such as messages, sounds, images, animations
As well as playing specific things, such as the loading and end screen for example
This file also can free the specific resources
***
**GameLogic:**
This is the core loop for the game, which opens the graphical window, loads resources, refreshes the screen, handles user input and waits for the user to close the windows before exiting the program
***
**GameController:**
Essentially controls what happens over the course of the game
Initialises the core objects used by the program and changes can based on the state of objects

As well as change the current state of the game, drawing different screens based on what the state of the game is 
Handling user input different, based on what the state of the game is  
***
**EndingGame:**
Controls have happens at the end game screen after the game has concluded
***
**DiscoveryController:**
Handles the attack on a specific co-ordinates for a player
***
**DeploymentController:**
Controls the players actions during deployment phase
***
_**./Model Files**_

These files seemed to related purely to the game play aspects of the software, i.e. how do the player take turns, how does the AI run?, etc

***
**AIHardPlayer:**
hard AI for opponent
***
**AIMediumPlayer:**
medium AI for opponent
***
**AI option:**
An enum that sets the different AI levels
***
**AIPlayer:**
The class that calls the different AI level, and is responsible for the actual AI player turn happening
Uses the selected AI class to fire at coordinates, checking they are valid
***
**AttackResult:**
Gives the result after a shot has been made, hence checking if there is an opponent's ships at you chosen coordinates
***
**BattleShipsGames:**
Adds two players to the game, ensures ships are deployed, check if players are destroyed and allows player to take their turns, i.e. shooting and swap players
***
**Direction:**
An enum dictating which way the ship can be oriented
***
**ISeaGrid:**
Provides read only data to player, allowing them to see and attack the opponent's grid.
***
**Player:**
Contains both the player and enemy's grids, checks if all ships are deployed and if all ships are destroyed
Contains method to randomize deployment 
***
**Result of Attack:**
An enum returning the possible results of an attack, either a hit or a miss
***
**SeaGrid:**
Is the grid upon which the ships are deployed
***
**SeaGridAdapter:**
Allows for the change in a sea grid, from the stock sea image asset to a ship image
***
**Ship:**
Contains information about the ship itself
i.e. ship name, size number of hits taken and their location
***
**ShipsName:**
An enum of the different ship names
***
**Tile:**
The visual representation of a co-ordinate on the game board
Has fields about where is it located, if there is a ship on it 
Has methods about what actions can be assign to it, i.e. shoot it
***
**TileView:**
An enum that dictates the different possible state for a tile
