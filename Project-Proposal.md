## Overview
### Introduction
You open your eyes.  
You are disorientated and you don't remember where you are or why you're here.  
Then a sound... a rustling in the shadows.  
Footsteps are approaching. You spot the familiar glint of armor emerge from the darkness.  
One, two, three, and more blades point menacingly in your direction. But you're not afraid.  
Now you remember.  
You're a knight and you know no fear.  
A blade of light manifests in your hands, a light amidst the darkness.

## Game Details
### Starting the Game
Users will begin the game by creating a new username. All player and game state data will be stored under each associated username. After creating a new username, players will be brought to a menu screen where they will choose from the following options:
* Start Game
* Help
* Settings
* Credits

After starting a game, players will spawn (appear) in the center of a map where they will have to survive against waves of enemies. Winning is caused by surviving through all waves and defeating the final boss.
### Controls
Players can move their character around the map using the _wasd_ keys.
* _W_ up movement
* _A_ left movement
* _S_ down movement
* _D_ right movement

Players can attack by clicking. When a player clicks, either a projectile will fire from the player in the direction of the mouse position or the play will swing a melee weapon in the direction of the mouse position, depending on "class" selection (e.g, wizard, knight, archer, or rogue).

### Points and Scoring (Tentative)
5 points will be awarded per enemy defeated to a maximum of 100 completion points. If a player _does not_ complete the dungeon (he doesn't get to or defeat the final level), the points awarded will be the total of all enemies defeated. If a player _does_ complete the dungeon, 100 points will be awarded and a multiplier will be applied based on completion time (lower times are awarded more points). Point calculation if a player completes the dungeon is as follows:

(1000 * (1/numberOfSeconds)) + 100 (completion) = total points
  
## Scope and Features
### C-Level
* runs on a Windows 10 platform
* has a GUI interface built using C#
* has a title screen that 
   * shows the game title, 
   * allows the user to 
      * select different level 
      * start game
      * navigate to the about, help, or high score screens
* has multiple levels of difficulty
* allows user to select difficulty level
* has basic sounds and effects
* has a cheat mode
* works on a 1440 x 900 display
* has a help screen explaining to the user how to play
* player/data saving
* live action gameplay/controls
* single enemy type (Sentry)
* basic player attacks
* final boss round
* minimal art/assets
* uses good object-oriented patterns and techniques (e.g., Model View separation)

### B-Level
* minimal frame (player/enemy) animations
* multiple enemy types and behaviors

### A-Level
* multiple player attacks/abilities
* improved art/assets

### Bonus
* Easter eggs
* high frame count animations
* character customization
* music

