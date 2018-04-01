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
  * enemy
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
  * enemy
    * Datatype: Enemy
    * This variable is used to remove the selected `enemy` from the `Entities` list
* Methods
  * DoKill
    * This method sets enemy to the selected `id`
  * Execute
    * This method removes `enemy` from `Entities` at the selected index

### Enemy - Abstract Class
This class is for spawning using polymorphism
* Variables
  * Health
    * Datatype: int
    * This variable is used to store the enemy's health
  * Id
    * Datatype: int
    * This variable is used to keep track of entities
  * EnemyLoc
    * Datatype: Location
    * This variable keeps track of the enemy's location (x and y)
  * Image
    * Datatype: string
    * This variable sets the enemy's image
  * nextId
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
    * Removes enemy health
    * Used for polymorphism
  * AddEnemyHealth
    * abstract
    * Adds enemy health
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


### Player

### Spawn

### World