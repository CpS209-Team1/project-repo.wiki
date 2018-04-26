## Project Overview

**Silent Knight** is a top-down, dungeon style survival game. Your goal is to fight your way through five waves of enemies and defeat the final boss at the end of the dungeon as fast as possible. You can control your character to move around the map and can attack enemies. Your health, however, is limited so you must attack and evade in order to survive. Make it through five waves of enemies and you'll be faced with the final boss. This enemy will be much more powerful and will take more effort to defeat. 


### Characters

**Knight**: The player is the protagonist in **Silent Knight**. The knight awakens in the dungeon unaware of his whereabouts. The knight then remembers that he is a man of dignity and courage. He wields a strong and powerful sword which he uses to slay his enemies.

[**Skeletons**](https://github.com/CpS209-Team1/project-repo/wiki/Skeleton): The skeletons are an antagonist in **Silent Knight**. The skeletons are the poor undead souls of those previous knights who failed to escape the dungeon alive. The skeletons make it their mission to stop the knight from escaping the dungeon since the skeletons in their previous life were unsuccessful in escaping. The skeletons attack the player with melee weapons (club).

[**Trolls**](https://github.com/CpS209-Team1/project-repo/wiki/Troll): The trolls are an antagonist in **Silent Knight**. The trolls are the little guys in the dungeon. The trolls attack the player with melee weapons (knife).

[**Spider**](https://github.com/CpS209-Team1/project-repo/wiki/Spider): The spider is the main antagonist in **Silent Knight**. The spider is the final boss and will do all in her power to defend her dungeon. The trolls attack the player with melee weapons (knife).


### Story

You open your eyes.  
You are disorientated and you don't remember where you are or why you're here.  
Then a sound...a rustling in the shadows.  
Footsteps are approaching. You spot the familiar glint of armor emerge from the darkness.  
One, two, three, and more blades point menacingly in your direction. A blade of light manifests in your hands. Now you remember.  
You're a knight and you know no fear.


## Story Progression

The game starts off with the player awakening in the dungeon. They then see a sword and suddenly skeletons and trolls start to appear. The user will have a quick tutorial and then he will be thrown into the action. 

The player will play through 5 waves of enemies, each wave getting progressively harder, until the player is confronted by the final boss.

Once the player has defeated the final boss, the game is over and the score will be calculated accordingly.

### Goal

**Overall**: Escape the dungeon by defeating the final boss.  
**Gameplay**: Defeat enemies and advance to the next level.


## Gameplay

### User Skills

* Click to attack enemies
* Move using _WASD_ keys


### Progression and Challenge

Enemy spawn will increase with each wave. The amount spawned will be calculated with:

10 + LevelNum * 2

The payer will start off with 20 health and there is no way the player can regain health. The player will inflict 2 damage per attack. In the A level players will be able to use melee or ranged weapons.

The player will encounter a boss at the end of each dungeon.

### Difficulties

There will be an Easy, Normal, and Hard.

Easy- Enemies have a base health of 5 (Skeleton), 2 (Troll), 20 (Spider)  
Normal- Enemies have a base health of 10 (Skeleton), 5 (Troll), 30 (Spider)  
Hard- Enemies have a base health of 20 (Skeleton), 8 (Troll), 40 (Spider)  

Health increases by the product of the wave number multiplied by the difficulty number (Easy 1, Normal 2, Hard 3).

### Boss

The boss will be a creature from the unknown depths of the earth's crust: the spider. He will have a health of 20 (on easy) and will attack the player with 5 (on easy) attack damage.

### Saving

Saving is invoked when a level is completed or by the player pressing `Escape` and then invoking save from there.

### Scoring

Points will be awarded per enemy defeated to a maximum of 100 completion points. If a player does not complete the dungeon (he doesn't defeat the final level), the points awarded will be the total of all enemies defeated. If a player does complete the dungeon, a multiplier will be applied based on completion time and health (lower times are awarded more points). Point calculation if a player completes the dungeon is as follows:

(1000 * (1/(numberOfSeconds/health))) + 100 (completion) = total points

### Cheat Mode

Upon activating cheat mode, the player will be made invincible to enemy attacks.

### Controlls

The user will use **W**, **A**, **S**, **D**, and mouse clicks when playing the game.

W- Up  
A- Left  
S- Down  
D- Right  

Left Mouse Click- Attack

To attack, the player will have to face the direction in which they wish to attack. The enemies have to be within a 30 pixel radius of the player.

### AI

10 enemies will be spawned in waves randomly throughout map and they will migrate towards the player. When the enemies are within a certain distance from the player, the enemies will attack the player.

### Art Style

Silent Knight is a pixel top down game. There will be custom made 2d pixel sprites. The design should resemble [Hazelnut Bastille](https://www.aloftstudio.com/hazelnutbastille)

![Image](https://github.com/CpS209-Team1/project-repo/blob/master/temp/sketch.JPG)

### Sounds

* Sword Swoosh


## Technical Description

The game will be a Windows PC based game with a custom game engine.


### Demographics

* **Age**: Everyone  
* **Sex**: Male and Female  


### Localization

English


### Planned Implementations

* has a title screen
* has an about screen
* has a high score screen
* allows user to select difficulty level
* has basic sounds and effects
* has a cheat mode
* has a help screen explaining to the user how to play
* player/data saving/loading
* live action gameplay/controls
* multiple enemy types
* basic player attacks