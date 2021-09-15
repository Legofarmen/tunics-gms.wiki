# Goal of this list
This will be a list of items to consider to include and program in the game.
For an item to be added it has to strictly solve one or more obstacles.

This footer will serve as a canvas for ideas and possible inclusions.
To include and item on the list, please follow the following format:

1. Name: **"ExampleItem"**
2. ObstacleType : **"ObstacleName"**
3. DamageType: **int**         

At number 2 (ObstacleType) you must choose one or more obstacles that this item can solve from the ones mentioned in "Equipment & Obstacles" page. 
Number 3 (DamageType) is an integer, to determine if the mentioned item will interact with enemies as well, and can be used as a combat tool or weapon.
* Setting 0, will mean it does not deal damage, therefore, it does not interact with enemies in any way, shape or form.
* Setting 1, will mean it's a tool that doesn't deal damage, it can however handicap an enemy in a certain way.
* Setting 2, will mean it's a damage dealing weapon.
* Setting 3, will mean it doesn't exactly fit in any of the categories mentioned, this category could be for items that affect different entities in different manners, or depend on their context of use.

## List of Possible Items

ItemBow:
* Name: "Bow"
* ObstacleType: "Hit"
* DamageType: 2

ItemBomb:
* Name: "Bomb"
* ObstacleType: "Hit","Destroy"
* DamageType: 2

ItemGrapplingHook:
* Name: "Grappling Hook"
* ObstacleType: "Hit","Swing"
* DamageType: 1

ItemIronBoots:
* Name: "Iron Boots"
* ObstacleType: "Sink"
* DamageType: 0

ItemMorpher:
* Name: "Morpher"
* ObstacleType: "Shrink","Destroy"
* DamageType: 0

ItemMirror:
* Name: "Mirror of Pure Light"
* ObstacleType: "Burn"
* DamageType: 1


