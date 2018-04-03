## UML Class Diagram for Game Model Classes
![UML Class Diagram for Game Model Classes](https://github.com/CpS209-Team1/project-repo/blob/master/ClassDiagram.PNG)
## Class
### Command - Abstract Class
This class is for executing commands on enemies using polymorphism
* Variables
  * None
* Methods
  * Execute
    * This method is for polymorphism

### DoCreate
This class is for creating new enemies
* Inheritance
  * Command
* Variables
  * `enemy`
    * Datatype: Enemy
    * This variable is used to create a new `Enemy` and add it to the `Entities` list
* Methods
  * DoCreate
    * This method creates a new method of the specified enemy
  * Execute
    * This method adds `enemy` to the `Entities` list

### DoKill
This class is for removing defeated enemies from the game
* Inheritance
  * Command
* Variables
  * `enemy`
    * Datatype: Enemy
    * This variable is used to remove the selected `enemy` from the `Entities` list
* Methods
  * DoKill
    * Parameters
      * `id` (int)
    * This method sets enemy to the selected `id`
  * Execute
    * This method removes `enemy` from `Entities` at the selected index

### Enemy - Abstract Class
This class is for spawning using polymorphism
* Variables
  * `Health`
    * Datatype: int
    * This variable is used to store the enemy's health
  * `Id`
    * Datatype: int
    * This variable is used to keep track of entities
  * `EnemyLoc`
    * Datatype: Location
    * This variable keeps track of the enemy's location (x and y)
  * `Image`
    * Datatype: string
    * This variable sets the enemy's image
  * `nextId`
    * static
    * Datatype: int
    * This method increments the id count 
* Methods
  * GetKind
    * abstract
    * Returns the enemy type
    * Used for polymorphism
  * UpdatePosition
    * abstract
    * Update's the enemy's position
    * Used for polymorphism
  * RemoveEnemyHealth
    * abstract
    * Parameters
      * `amount` (int)
    * Removes `amount` from enemy health
    * Used for polymorphism
  * AddEnemyHealth
    * abstract
    * Parameters
      * `amount` (int)
    * Adds `amount` to enemy health
    * Used for polymorphism

### Skeleton
Creates a skeleton entity.
* Inheritance
  * Enemy
* Variables
  * Inherited from Enemy
* Methods
  * Inherited from Enemy

### GameController
Controls game's main functions.
* Variables
  * None
* Methods
  * ComputePlayerMove
    * Parameters
      * `x` (double)
      * `y` (double)
    * Updates the player's location
  * MoveEnemies
    * Calls Enemy's `DoMove` method
  * ComputePlayerAttack
    * Calculates the enemy's attack to see if attack was successful
  * ComputeEnemyAttack
    * Calculates the enemy's attack to see if attack was successful

### struct Location
Keeps track of player and entity locations
* Variables
  * `X`
    * Datatype: int
    * Player / entity's X coordinate
  * `Y`
    * Datatype: int
    * Player / entity's Y coordinate

### Player
Keeps track of player stats. Singleton
* Variables
  * `Health`
    * Datatype: int
    * Keeps track of player health
  * `PlayerLoc`
    * Datatype: Location
    * Keeps track of player's x and y coordinates
* Methods
  * RemovePlayerHealth
    * Parameters
      * `amount` (int)
    * Removes `amount` from player's health
  * AddPlayerHealth
    * Parameters
      * `amount` (int)
    * Adds `amount` to player's health

### Spawn
Controls enemy spawns
* Variables
  * None
* Methods
  * DoSpawn
    * Parameters
      * `enemyCount` (int)
    * Spawns `enemyCount` enemies

### World
Keeps track of world entities
* Variables 
  * `Entities`
    * Datatype: List<`Enemy`>
    * Keeps track of enemies in the game
* Methods
  * AddEntity
    * Adds `Enemy` to `Entities`
  * RemoveEntity
    * Parameters
      * `id` (int)
    * Removes `Enemy` by `id` from List
  * GetEntityByID
    * Return Type: `Enemy`
    * Parameters
      * `id` (int)
    * Gets `Enemy` from `Entities` by `id`

### HighScore
Keeps track of the high scores of the game
* Variables 
  * `highScoreDictionary`(Dictionary<string,string>)
    * Holds score/player value pairs
* Methods
  * ProcessHighScores()
    * The main method that calls all the others
  * ReadScores()
    * Parameters
      * `highScoreDictionary` (Dictionary<string,string>)
      * 'scoreList' (List<string>)
      * 'filename' (string)
    * Reads in the high score data stored in the text file
  * WriteScores()
    * Parameters   
      * `highScoreDictionary' (Dictionary<string,string>)
      * 'filename' (string)  
    * Writes the high score data into the text file
  * SaveIfHighScore()
    * Parameters   
      * 'highScoreDictionary' (Dictionary<string,string>)
      * 'scoreList' (List<string>)
      * 'maxEntries' (int)
      * 'playersScore' (int)
    * Saves the player's score in the text file if it is one of the 
      [maxEntries] scores
  * MakeStorableScore()
    * Parameters
      * 'playersScore' (int)
    * Makes the player's score unique by putting a sequence number
      on the end of it.
  * DisplayHighScores()
    * Parameters
      * `highScoreDictionary` (Dictionary<string,string>)
      * 'scoreList' (List<string>)
    * Displays the HighScores screen, showing the top [maxEntries] scores
      along with the scoring players' names.

