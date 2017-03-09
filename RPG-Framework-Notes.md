Stat<T>
StatType
StatModifier<T>
EnergyUse : Stat<float>
EnergyGeneration : Stat<float>
EnergyCost : Stat<float>
Range : Stat<float>
Speed : Stat<float>
StopMovement : Stat<bool>

MinMaxStat<T>
MinMaxStatModifier<T>
MinMaxStatType : StatType
Damage : MinMaxStat<int>
Repair : MinMaxStat<int>
Chance : MinMax<float>

RangeStat<T>
RangeStatType : StatType
RangeStatModifier<T>
Time : RangeStat<float>
Condition : RangeStat<int>
Energy : RangeStat<float>


AgentController

PlayerController: AgentController
AIController: AgentController

AgentSystem

ConditionSystem: AgentSystem
EnergySystem : AgentSystem
MovementSystem : AgentSystem
WeaponSystem : AgentSystem
AbilitySystem : AgentSystem


IStatConsumer<T>
IStatProducer<T>
IStatHolder<T>
IStatModifier<T>

Item

UseItem : Item
ResourceItem : Item
ModifierItem : Item
Equipment : Item
Arm : Equipment
Torso : Equipment
Head : Equipment
Propulsion : Equipment

Config Files

Database

Config
AI
	NPCProfiles
	CreatureProfiles
Characters
	Creatures
	NPCs
	Player
Effects
	SoundEffects
	GraphicEffects
Items
	Equipment
		Arm
		Head
		Torso
		Movement	
	Consumables
	Resources
RPGFramework
	Stats
	Abilities
	Skills
UI
	UIStyle


Namespace Changes

DaleranGames
DaleranGames.AI
DaleranGames.Characters
DaleranGames.Effects
DaleranGames.Items
DaleranGames.RPGFramework
DaleranGames.Tools
DaleranGames.World
DaleranGames.UI

Animations

Required:
Hit
Attack
Block
Repair
Move Up, Down, Left, Right


Future:
Charge
Power Attack
Use

Required Assets:
Legs/Tracks (4 directions: static, move animations)
Torso (4 directions: static, idle animations)
Head (4 directions: static, idle animations, hit animations)
WeaponArm (4 directions: static, attack animations, hit animations)
UtilityArm (4 directions: static, block animations, hit animations, repair animations, charge animations)

Future:
GunArm (4 directions: static, firing animations)



RPG Framework:

Shared Stats
	Condition
	Energy
	Damage
	

Ability Types
	Passive: Always providing modifiers while attached to the player
	Toggleable: The ability can be toggled on and off at will by the player (Comes in hold and switch varities)
	Triggerable: Provides an instant 

AbilityTargets
	Self
	Target
	Area
	Projectile 

Modifier Results
	Add
	Multiply

Modifier Types
	Instant: Permanently modify a stat by +1
	Rate: While active, permanently add and addition +1 permanently to a stat every second untill deactivated
	Constant: Always provide a +1 to a stat untill the modifier is removed or deactivated

Modifier Scope
	Global: Effects all stats for everyone
	Character: Effects all stats on every item and ability
	Item: Effects all stats on a particular item
	Ability: Effects only the stats inside an ability

Skill: Adds modifiers to all stats on a character and allows the use of an ability
Item: Holds shared stats required for all abilities and hold abilities


Example Abilities
Move
Sprint
Dash
Dodge

Attack
Power Attack

Repair

Block



Left Mouse can toggle multiple abilities at once and so can right mouse
The amount of abilities that can be toggled over time can upgraded over time


Character Heiarchy

Character
-Energy
-Action Timer
-CPU
-Input Direction
-Selected Actions
-Weight
-Abilities
	Head
	- SensorRange
	- CPU Modifiers
	- Condition
	- 
	Torso
	- 
	- 
	
	

