# Model
## Storing Data
Game state and player data will be stored via a json file according to each individual username. Upon the user's logging in, a virtual collection of the player's data will be created, accessed, and changed accordingly. After the user saves or exits the game, the json file will be overwritten with the appropriate changes.

## Classes
Here are several ideas for classes that may be implemented:
### Model
* PlayerGamestate (holds a current version of a particular player's game state)
* Load/Save-state (responsible for (de)serializing game state data)
### Gameplay
* World (contains a list of active entities)
* GameController (contains aspects such as scoring, time, (re)loading a new world instance, and determining win/loss conditions)
* Player (class containing player data)
* Enemy (parent class for all enemy types)

# View
## Title Screen and Menus
Multiple windows can be handled with the "Pages" feature in WPF.
A video showing on how this can be accomplished can be found [here](https://youtu.be/aBh0weP1bmo).
By using pages, windows can be customized directly in the windows editor and not generated purely through C# code.




