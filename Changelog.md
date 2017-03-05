# v4 Zelda Style Prototype
## v4-1 Small improvement and bug fixes

### Visual / Audio Changes
* Camera is now pixel perfect for most common resolutions
* Add software cursor 
* Added smaller cursor between the mouse and the player to better judge attack direction
* Cursor now changes color when a successful attack is predicted (not a sure thing however)

### Bug Fixes
* Deleted unused tags
* Disabled zoom feature (will be replaced by a look feature later)
* Fixed issue when attacking too quickly the hit would not register
* Fixed issue where attempting to move and attack would stop the attack dash
* Fixed player blinking on repair
* The road algorithm now will no longer draw next to the exit and also shouldn't crash the map generator
* Fixed issue where it would get stuck on the starting screen

## v4 Zelda Style

### Gameplay Changes
* Added action RPG/Adventure game style movement
* Time slows to 5% when the player is not moving or attacking
* Created enemy AI that will always come after the player and attack anything it bumps into with the exception of other enemies
* Enemies now have different speeds
* Added a simple attack that also executes a dash when clicked
* Added crystal item that sometimes drops from players
* Added ability to repair yourself with the 'F' key.
* Energy is now expended over time for movements and for attacking
* Enemies can no longer spawn within 5 tiles of the entrance tile

### Visual / Audio Changes
* Added a custom square hardware cursor

### Bug Fixes
* Game state machine added in the background to cut out a lot of bugs that were occurring due to functions called at the wrong time.


# v3 Grid based prototype

### Gameplay Changes
* Added ability to repair yourself with the F key. 
* Added the ability for the player to attack the enemy
* Added condition for both enemies, players, and destructible objects instead of using energy
* Player dies when running out of energy or condition
* 1 Energy is expended for movement while 2 is expended for attacking
* Added quit key

### Visual / Audio Changes
* Enemy sprites stick around after death
* Added hit and charge color flashes for better feedback
* Added Tutorial screens and a simple UI bar for condition and energy
* Entrance and the exit now in the correct position
* New map algorithm that draws a path from the entrance to the exit

# v2 Scavengers Sci-fi Reskin

### Visual / Audio Changes
* Changed all the scavengers sprites to sci-fi
* Added new player and enemy sprites
* Changed the food to energy and allowed the drops to remain visible after pick up
* Created new terrain generation algorithm that can take a map template of tiles and generate a map based on the context of the tile (eg. ne corner tile goes at the ne corner of the island)
* Generator is now capable of adding a base terrain the having variable chances of adding details.
* Split the obstacles into a plant and ruin obstacle categories
* Added custom sound effects
* Added all new animations as well as enemy hit animations


# v1 Scavengers Prototype
* The goal is to see how many zones you can go through before running out of energy or dying. 
* Food is expended by moving or attacking and can be replenished by food items. 
* Added grid based movement and attack
* Using Unity's scavengers sounds and sprites
* Added the ability to attack obstacles 
* Simple enemy AI where the enemy can attack you which reduced your food
* Added two enemies, one with low attack and one with high attack
* Added simple animations for player attack, player hit, zombie attack, and idle
* Player dies when running out of food
