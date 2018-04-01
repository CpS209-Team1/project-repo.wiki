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
    * This variable is used to remove the selected `enemy` from the `Entities` list
* Methods
  * DoKill
    * This method sets enemy to the selected `id`
  * Execute
    * This method removes `enemy` from `Entities` at the selected index

### Enemy

### GameController

### Player

### Spawn

### World