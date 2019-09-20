# DP1 Team 3 - Battleship Project Meeting 1

1. [D1 Trello Board](#D1)
2. [D2 Toggl Project](#D2)
3. [D3 VB.Net Code on Github](#D3)
4. [D4 Converting Tools](#D4)
5. [D5 The Coding Standard](#D5)
6. [D6 List of Files](#D6)
7. [D7 TODO, BUG, FIXME Comments](#D7)
8. [D8 Code Documentation](#D8)
9. [Extension Ideas](#Extension-Ideas)

## D1 Trello Board
The trello board for the BattleShip project has been created and can be found here: https://trello.com/b/12CxMaQU/battleship-project

The columns we will used need to be decided upon during our next meeting.

## D2 Toggl Project
The toggl team project has been created and can be found here: https://toggl.com/app/team/3629663

## D3 VB.Net Code on Github
The base code for the Battleship project has been uploaded as can be seen in the group repository:
https://github.com/Thomas-Gill-96/DP1-Team-3-Battleship
## D4 Converting Tools
After doing research on tools that can convert VB (Visual Basic) to C# (C Sharp) codes, telerik online tool has been chosen by our group to do the conversion. It is a free online tool supported Progress Company and this website is built with Kendo UI, which can create a high-quality conversion and an easy-to-use interface. 
(Reference: http://converter.telerik.com/Home/About ).
In addition, there are other alternative for converting code from different language such as adding code converter extension on Visual Studio. However, considering the way of using online tool Telerik is more convenient for the whole team, we have finalised to this solution.
## D5 The Coding Standard
It is essential to have a clear coding standard that all members will follow in the process of developing this Battleship project. The coding standard brings many benefits such as code integration, maintenance, minimum communication between team members and so on. The common aspects of coding standard including Naming Conventions, Formatting and Indentation, Comments and Documentation, Classes functions and Interfaces, Pointer and Reference usage, and Testing (Preference:https://www.valid-computing.com/benefits-of-coding-standards.html). Although, there are many standards from different sources or for different coding languages, it is more important to follow a certain standard for the project and all members agree on that. Following is a good source that our group is using for coding standard. 
The link to Coding Standards and Best Practise: https://www.aversan.com/coding-standards-and-best-practices-2/ .
For this specific project that is coded in C#, our group follows the Programming Guide from Microsoft in the following link:  https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions .

## D6 List of Files
### Animations Folder
* Splash.txt.

This file is responsible for creating the splash and explosion animation in the game.
* Startup.txt

This file is responsible for the animation at the start of the game. The SwinGame splash screen animation.
### Bundles folder
* FileDialog.txt

This file is responsible for the program to access the files needed for the game such as images, fonts, sounds.
* Splash.txt

This file loads all the resources needed by the splash screen. The splash screen is the load up screen during the startup of the program

### Fonts folder
* Arial.ttf
* Cour.ttf
* Ffaccess.ttf
* Maven_pro_refular.ttf

These files each have different fonts that you can install into your computer which will be accessed and used by the program.

### Images folder
* Deploy.jpg

This is the background of the game during deploy stage. This displays all your ships you can deploy on the board as well as the board to deploy your ships
* deploy_button_hl.png

This is a button used to deploy a ship. This is an overlay button on each ship.
* deploy_dir_button_horiz

This picture highlights the right arrow indicating that the ship direction is horizontal when you deploy
* deploy_dir_button_vert.png

This picture highlights the up arrow indicating that the ship direction is vertical when you deploy
* deploy_play_button.png

Once all your ships have been deployed, this button will start the game
* deploy_randomize_button.png

This button will randomize the deployment positions of your ships.
* discover.jpg

This picture is the background of the battle stage. This displays you and your opponents board and the scores of the game
* explosion.png

This picture is used to create an explosion animation when a ship is hit.
* fdFile.png

This file is not used
* fdFolder.png

This file is not used
* FileDialog_Active.png

This file is not used
* FileDialog_Background.png

This file is not used
* FileDialog_Inactive.png

This file is not used
* FileDialog_Scroll.png

This file is not used
* FileDialog_ScrollSmall.png

This file is not used
* loader_empty.png

During the start of the startup load screen, this image will display indicating that the game is starting to load
* loader_full.png

During the end of the startup load screen, this image will display indicating that the game is almost finished loading.
* main_page.jpg

This is the background for the main menu page
* ship_deploy_horiz_1.png
* ship_deploy_horiz_2.png
* ship_deploy_horiz_3.png
* ship_deploy_horiz_4.png
* ship_deploy_horiz_5.png

These images are ships varying in size from 1 block to 5 blocks in the horizontal direction
* ship_deploy_vert_1.png
* ship_deploy_vert_2.png
* ship_deploy_vert_3.png
* ship_deploy_vert_4.png
* ship_deploy_vert_5.png

These images are ships varying in size from 1 block to 5 blocks in the vertical direction
* splash.png

This picture is used to create a splash animation when a shot is missed.
* SplashBack.png

This picture is the background of the startup screen when the program is opened.
* Swinburne.jpg

A logo of Swinburne university. This file is not used
* SwinGameAni.jpg

This file is not used
* SwinGameAni.png

This file is not used
Animations for the swingame program

### Panels folder
* Filedialog.txt

This file loads up other files to create panels

### Sounds folder
* Error.wav

During ship deployment phase, this file is played when you try to deploy a ship on top of another ship. During play phase, this file is played when you try to hit a location that has already been hit.
* Hit.wav

This sound file is played when a ship has been hit.
* Horrordrone.mp3

This file is the background music for the main menu screen. It is played after the program is loaded from startup.
* Lose.wav

This sound file is played when you lose the game
* Sink.wav

This sound file is played when a ship is fully destroyed
* SwinGameStart.ogg

This file is first played when you open the program during the loading screen


* SwinGameStart.wav

This file is not used in the program
* Watershot.wav

This sound file is played when a shot is missed
* Winner.wav

This sound file is played when you win the game.


* Highscores.txt	

This file records the top 10 high scores.
* swinGame.icns

This is the apple version of the image of the icon for the program

* SwinGame.ico

This is an image of the icon for the program

## D7 TODO, BUG, FIXME Comments
A list of errors has been made based of what can be obviously found. There is a great likelihood that there are more errors and some of the found ones are not actually errors, mostly which are potential bug fixes. Some of the code has been commented out in some sections, indicating either errors or TO-DO segments.
The list of errors can be found on the Trello board here: https://trello.com/b/12CxMaQU/battleship-project

## D8 Code Documentation
The existing base code for the Battleship project has a moderate amount of documenting in the form of comments throughout each source file. Every source file does consist of some level of commenting. Many key functions have been explained well though there are still several items that should be commented for easier reading. As the team converts this code into c#, we will also need to be wary of which areas lack documentation. If appropriate comments have already been made in the base code we can simply use them in the reformed code. However, the team must be wary of making any changes to functions or groups of code that already have existing comments to ensure they remain consistent. Additionally, if we believe some sections should be documented more than the existing code, we will be able to make these changes.

## Extension Ideas
* Additional types of attacks with a limited amount of uses. An example of this could be the ability to attack twice in a turn or the ability to attack an entire row/column of the board.
* Change existing images for hit and miss tiles to more detailed images