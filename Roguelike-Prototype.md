## Vision

### Vision Statement
A roguelike where you play a robot that builds itself from scavenged components in a randomly generated sci-fi fantasy world.

### Gameplay and Combat
The gameplay is designed to feel tactical and calculating. The player has time to pause and think about their actions before carrying them out. It is also designed to implement basic survival features that will allow the player to make the decision on whether to fight or flee from enemies depending on the situation. The slow down mechanic in V4 is the primary mechanic that allows a twitch based twin stick game feel more tactical. The player should master how to use their skills and equipment to position for the best attacks instead of responding with quick reflexes.

### The World and Setting

The setting takes place in a primitive but sentient robot culture devoid of any significant biological life. Whoever created the robots are gone adn the robots have developed an independent culture part from their makers. While sentient, the robots do not possess the knowledge or skill to create new robots or even how to program them. All robots are assembled from older used components that litter the world. The software that form's their abilities, knowledge, and personality is old, buggy, and prone to failures. Their sense of self is lost whenever they completely lose power. This should drive the player to always scavenge for new parts and make it feel as though they are always falling apart and in need of something bigger and better. Even though you die, you keep the same character with the same abilities and only lose skill and quest progress. Esentially you will inherit most things from your previous playthrough.


## Current Build
There are currently two different builds of the game that are being evaluated for further iterations. The first is a traditional turn based rouge-like where the world moves when you do. This is the easiest to iterate on and balance due to the simpler rule set. The second is a free moving action RPG style where time slows when you stop moving. 

**Testing Notes**
* It is recommended to play the game windowed at 1024 x 768 until other resolutions have been tested.
* The game is very simple and is only meant to evaluate mechanics. More features will be added once the game's core mechanics are decided and play tested.
* Please evaluate mechanics not on the fidelity or balancing, but on the potential for fun gameplay. If the system does not seem fun, please submit a feedback issue. Instructions for how to do so are located at the bottom of the screen.

### v3 Grid Based
* A simple grid-based rogue where every turn you take the enemy moves. 
* The enemy skips every other turn so they are perceived to always be "Slower". 
* Most actions and combat are performed simply by walking into items and enemies. 
* There is only one ability to repair yourself with the F key. 
* The goal is to see how many zones you can go through before running out of energy or dying. 
* Energy is expended by moving or attacking and can be replenished by crystals. 
* Plants and ruins can be destroyed to create new paths through the level.

### v4 Zelda Style
* Action RPG style where the enemies slow down to 5% time speed when you stop moving.
* Enemies can be slower or faster than the player.
* The player can execute a dash attack by pointing the cursor in the direction of the attack and left clicking.
* There is only one ability to repair yourself with the right mouse button.
* The goal is to see how many zones you can go through before running out of energy or dying. 
* Energy is expended by moving or attacking and can be replenished by crystals. 
* Plants and ruins can be destroyed to create new paths through the level.
* Crystals sometimes drop from enemies.

## Planned Features

### v5 Stats, Items, and Abilities
* Level up by killing enemies to increase your stats.
* Plant matter drops from plants, scrap drops from ruins, and various items drop from enemies.
* Crystals removed.
* Burn plant matter for energy and repair yourself with scrap metal
* Repair, power attack, and ranged ability that can be leveled up
* Weapon, armor, and CPU items that can be equipped
* Tooltip system to view player and enemy stats.
* Stats, abilities, and inventory panels
* New player and enemy sprites
* Enemy governed by simple finite state machine AI (patroling, chasing, attacking, running)
* New enemy

### v6 World Builder
* Hub city with a simple shop and a few NPCs
* Basic dialog (no branching dialog yet)
* New map generation algorithm that links several different types of rooms together
* Boss room at the end of a dungeon run that grants a lot of experience and a good item
* Palette switching which will add more varied landscapes with the same tileset
* Dungeon will be rendered in one scene
* Up to 5-6 enemy types each with its own mechanic

### Ideas and mechanics to consider
* Energy recharges automatically and is only used for abilities and special attacks (basically mana)
* The energy generation of the robot allow it to use more skills
* Each of your limbs will have its own health

## Reporting Bugs or Other Feedback
If any bugs are encountered or if you have any feedback please report them on the roguelike-prototype depository's [issue tracker](https://github.com/Daleran-Games/rougelike-prototype/issues).

1. Check the issue tracker to see if the bug you encountered or feedback is already tracked. If it is, add any new information by clicking the issue, writing in the comment box, and clicking the comment button.

2. Click the new issue button in the top right corner and give it a title starting with the version number (eg v4) and a short description.

3. Select a label based on the category of bug or feedback.

4. Select the milestone that corresponds with the version the bug or feedback was encountered on. Don't worry about assignees.

5. Fill out the issue with as much information as possible and attach screenshots if relevant. Then submit the issue and it will be tracked.

