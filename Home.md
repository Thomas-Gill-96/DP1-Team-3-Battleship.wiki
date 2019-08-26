# DP1 Team 3 - Battleship

1. [Overview of the gameplay](#Overview-of-the-gameplay)
2. [Game screens and flow](#Game-screens-and-flow)
3. [User interface](#User-interface)
4. [Gameplay](#Gameplay)
5. [Assets](#Assets)

## Overview of the gameplay
The Battleship game was created a long time ago and it has origins of a French Game called L'Attaque which was played during World War I. After the first commercial version of the game was released in The US, many of other versions was published in the 1930s and 1940s. The game was originally designed to play with pre-printed pads of paper, then it was developed to plastic boards and pegs version and finally became computer game in 1979. It is such a famous game that it inspired other people to create a Battleship science fiction movie. For developing a digital version of Battleship game, it is planned to develop on .Net framework platform and code using C# language. The visual style and audio style will use the resource of SwinGame Library. The players can easily interact with the game through the SwinGame Interface Window. 
## Game screens and flow
The game will start on a main screen, promoting the game title and concept art of battleships in the background. There is also a number of options the player may select from the main menu locate on the main screen. There are three(3) options to select from. First option is to play the game. The game will prompt both player to enter their names and then launch the main game. The second option is to change the settings of the game. This option will open up the options menu to modify the sound and brightness of the game. The third option is to quit the game.
The main game will have a game grid displayed that will allow the active player to place their battleship pieces. A background of sea-blue with player names will also be displayed. Once a player has won the main game will close down to the victory/defeat screen, promoting the winner with a score of how many ships remained at the end of game. Some statistics such as time taken, accuracy of shots, etc are also displayed as well. A prompt to return to the main menu screen will also be displayed.

## User interface
Main Menu
* Play background music.
* Mute button to mute background music.
* Display the "Play Game" button to start the game.
* Display the "How to play" button to learn the game.
* Display the "Options" button to change game settings.
* Display the "Credits" button to open the credits page.
* Display the "Quit" button to exit out of the game.

In Game
* Play in-game music.
* Display a grid board.
* Display scores of player and AI.
* Ship preparation phase allows players to interact where they put their ships.
* Display all ships of the player on the board.
* Display reset button to restart the game.
* Display exit button to go back to main menu.
* Show a bullet when a ship hits another ship.
* Increase player score when player hits AI ship.
* Increase AI score when AI hits player ship.
* User can pick a spot on the grid to attack.

End Screen
* Play background music.
* Display "play again" button.
* Display "quit" button.
* Display "main menu" button.

## Gameplay
Battleship is a turn-based game played by 2 players. The game is played on a grid board with each square of the grid being assigned a coordinate. Each players grid must be out of site of the opposing player. The player owns multiple ships of varying sizes that are placed upon the grid. Each player then takes turns calling out coordinates on the grid with the opposing player responding with "hit" or "miss" depending on whether a ship is sitting on the elected spot. The player will also announce when a ship has been sunk, which will occur when every coordinate the ship sits on has been called out. The first player to sink their enemies ships wins.

## Assets
* Battleship icons for each player (May contain various models for each player)
* Grid image
* Ship hit audio file
* Ship sunk audio file
* Game over audio file