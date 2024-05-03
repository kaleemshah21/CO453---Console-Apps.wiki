# Game Description

This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app can be developed using C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  This video [The Best Games Made with MonoGame](https://www.youtube.com/watch?v=0S8pixXWqD0&ab_channel=AskGamedev) is a good introduction to the history of MonoGame.

If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Take a copy if this wiki page and come back from Easter with a selected game outline including a general description of the game and a list of specific features that match the original user requirements.   

You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this       
[App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) or     
[App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)      
[Blank MonoGame using OpenGL for Mac and Windows](https://github.com/BNU-CO453/MonoGameOpenGL.git)
   
![MonoGame](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20MonoGame.jpg)
# General Game Requirements
*The student must remove these general features and replace them with a specific game summary and list of proposed specific game features to gain the marks.  The deadline is Week 11*

Proposed Features:

-The player can move in all directions

-There must be some sort of object that gets in the players way e.g. enemies and blocks

-the player will have a health value which decreases if enemies hit the player

-there must be at least 2 levels

-the characters must be animated

-each level should have a different theme / sprites

-there must be fixed objects like blocks

-the player must be able to shoot projectiles

-the game must have sound effects

Brief overview of the game:


In this thrilling game, players take on the role of a lone human survivor in a post-apocalyptic world overrun by zombies. Spanning three intense levels, the objective is to defeat all zombie enemies within each area to progress. With each level conquered, the challenges increase, demanding strategic combat and quick reflexes. Successfully clearing all three levels results in ultimate survival and victory over the relentless undead hordes.


## Basic Features
1. The player can move a character around the screen to accomplish some objective.
2. Other moving objects/characters will try to stop the player accomplishing their objective.
3. As the player proceeds their score can be increased by certain acts.
4. As the player proceeds their time/health/energy or some other attribute will be decreased by certain acts.
5. There should be graphical setting or background for the game.

## Advanced Features
6. The game contains fixed objects such as walls, trees, rocks.
7. The game should contain collision detection between the player object and other objects
8. Some of the moving characters are animated.
9. The game contains projectiles
10. The game can spawn enemies

## Outstanding Features
11. The game contains sound effects and music
12. The game demonstrates outstanding game play

# Game Analysis & Design
## Game Use Case Diagram 
Version 1:

![brave_7tyrgkka3T](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/2c184349-4288-4628-82b7-2145a1a8b8b5)

Version 2:

![image](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/c80cd092-9489-4e17-965d-6a828a4945ed)


## Use Case Descriptions 
| Use Case          | Description                                                                                                         |
|-------------------|---------------------------------------------------------------------------------------------------------------------|
| Start Game        | When the user clicks start game, the game draws all the sprites and the event loop starts, this is the start of the game.                                                     |
| Level 1        | level 1 or the game is drawn and started|
| Level 2        | When the user kills all enemies on level 1, level 2 sprites are drawn and level 2 starts
| Level 3        | When the user kills all enemies on level 2, level 3 sprites are drawn and level 3 starts                                                    |
| Win               | When the player defeats all the enemies in level 3, and is still alive, the player has won.                      |
| Lose              | When the player's health reaches 0, the player has lost.                                                            |
| End Screen          | When the player wins or loses, the appropriate text is displayed on screen (e.g., "You Win" or "You Lose") and the end screen is shown.                                        |
| Play again button    | When the player wins or loses and the end screen is shown, the play again button is also shown, which restarts the game.                                                         |
| Player Health == 0| When the player gets hit by enemy bullets, the player's health reduces by 50%. If the player gets hit twice, they die. If the player comes into contact with the enemies, they immediately die. |
| All Enemies Dead  | When the player shoots projectiles at the enemies and hits them, the enemies die. Once all enemies are dead, the condition is met.                                             |
| Player Health > 0 | If the player's health is above 0, then they haven't lost, and the game still continues unless all enemies are dead.                                                           |


## Game Class Diagram 

![Game class diagram](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/7bc2cf10-f7f0-458f-8afd-359a172ab024)

## Game Class Diagram 
*Sprites Inheritance: This must be reverse engineered after coding is completed*

# Game Testing

## Screen Shots
Start:

![python_8E1QRaGLaH](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/a0ad72b0-c834-4783-9f28-e1e37af34da2)

level 1:

![python_PNJQbdvyes](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/e0af3202-854d-4951-aeb9-9fc553d5e808)

level 2:

![python_ip0jtL04xN](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/c1103e26-60bc-42b8-8abf-206b15dec70b)

level 3:

![python_at7VIxNYXE](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/26850d51-681e-4124-923e-942530ce2a0d)

game over:

![python_beXNULzeY8](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/86b726e7-8e97-4bba-b137-031c8e08244a)

Win:

![python_3YaQHJtu6p](https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/807e40d4-86ad-4daa-9acd-8513eb022e68)

Live Demo 
Win:

https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/7cb9cccb-1c0f-45e2-869a-f70cc3bbc459

Lose:

https://github.com/kaleemshah21/CO453---Console-Apps/assets/80137233/f05a0468-9589-4959-acf6-d891db967a01

# Evaluation

all in all, I have met all the requirements that were initially set, I am incredibly happy with the animations and sprites used as well as the enemy behavior, however if I was given an opportunity to do it again with more time, I would have liked to add procedural generation to ensure that the enemies and map was different each time to give a fresh feel to each attempt, I would also have liked to implement powerups and upgrades to make the game a bit more fun. Another feature I would have liked to add is different types of enemies with different attributes e.g. different speed and health to make the game more enticing. I would also like to add boss battles to make the game last a bit longer.




