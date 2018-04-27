# Format
[Example data file here.](https://github.com/CpS209-Team1/project-repo/blob/master/Serialization/data.txt)  

@_PlayerName_:
* Player:  
* * Health: 20  
* * Location: 2,45  
* * PlayerScore: 45  
* * HealthLevel: 2  
* World:  
* * Attributes:  
* * * Border: 1000,800
* * * Difficulty: 2
* * * CheatMode: false
* * * LevelCount: 2
* * * Time: 34
* * Entities: 1
* * * Image: spider
* * * * Health: 5
* * * * Location: 34,6  

# Player
* Health - player's last saved health
* Location - player's last saved location coordinate
* PlayerScore - player's last saved score
* HealthLevel - player's last saved health level (determines player's max health)
# World
## Attributes
* Border - last saved canvas size
* Difficulty - selected difficulty level
* CheatMode - saved cheat mode switch
* LevelCount - last saved level number
* Time - last saved game timer
## Entities
* Image - entity's enemy type
* Health - entity's last saved health
* Location - entity's last saved location coordination