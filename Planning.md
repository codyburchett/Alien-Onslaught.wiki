## Planning:

I have been tasked with planning, testing and developing a computer game using advanced programming techniques. I will utilize a development process to help make informed decisions throughout the coding, testing and trialing of my program and show ongoing refinement to improve the functionality and quality of your program. To start with I had to come up with an idea for a game. I have decided to create a game in which the user will player will fight of swarms of alien.

## Inputs:

Player's name, number of lives, stop and start button, ability to move character up, down, left, right and ability to start and stop music. 

## Outputs:

Display players name, score and number of lives remaining, high scores, enemies following the player, the player moving around directed by the mouse and can rotate left and right, and a usable missile that will collide with enemies.

## Variables:

Both lives and score as an integer, area as a rectangle and player as a bitmap.

## Processing: 

The program needs to move the enemies across the panel directed towards the player. The program needs to check for collisions between the player and the enemies, and whether the enemies have passed through the player, hit the edge of the screen and updated the score and lives appropriately. If a certain score is reached, the enemy speeds increase. The player has a usable missile in which the program will need to check for collisions between the missile and enemies.Another timer will be used to animate the enemies, and another to animate the player and the missile. The program also needs to check for a key down event to see whether the left or right arrow key was pressed, to rotate the player and a mouse move event to move the player. There will also be a key up event to allow for smooth movement.

## Psuedocode:

Display initial screen

Declare variables to be used

Display instructions

Enter player name

Enter number of lives

When user clicks "start" enable timers to start the game

Repeat

Move enemies across the screen

Move player in response to the mouse and rotate in response to the arrow keys

If a missile hits an enemy
* Increase score by 1
* Display the score

If a enemy hits the player’s character then
* Decrease lives by 1
* Display the score.

If lives reach 0 then display game over screen
