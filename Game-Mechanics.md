This series of sections details all of the mechanics of the game, from movement to battling to RNG. It is somewhere between a developer guide and a player guide.

Where the feature is not currently implemented, an asterisk (*) is used.
***
## Movement
The movement in the game is tile-based, like the originals. The camera also follows the player, however this is currently somewhat jagged due to the way the camera is updated.
## Map Objects
This is the second feature the player can interact with. Every map has objects placed upon it, and these are tiles or sprites that interact with the player. They are either contained within the tile map or *within the JSON data files.

Some examples include:
* Walls - prevent player movement
* Water/Hills - only allow movement if the player is in the required vehicle
* Lava/Ice - deal one damage to all party members for each step
* Door - opens when the player walks through, but may require a key
* Portal - see below

### Portals
Portals are a special kind of map object that cause an update of the map, moving the player to a new tile map. These are mostly used to travel from the overworld to a dungeon or town, and to travel between layers in dungeons.
## Battles
Battles are the main way to gain XP and progress through the game.
### Encounter battles
These battles are initiated randomly as the player walks through the overworld or a hostile dungeon. All 4 party members face off against a group of enemies and turn-based combat commences. 
### Bullet-Hell battles*
These one-off battles are initiated at certain points throughout the game, and are required in order to progress through the game. They involve a RoTMG-influenced landscape boss battle, where the player must defeat the boss whilst dodging their attack patterns.
## Quests*
Quests create the story of the game and provide a reason to keep playing.  
Quests come in two flavours - storyline (required to continue) and repeatable (for XP grinding).