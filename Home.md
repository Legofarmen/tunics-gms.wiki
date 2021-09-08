Welcome to the tunics-gms wiki!

## Dungeon generation

This is a reverse engineering of the algorithm implemented in Tunics! 0.3.
This description may deviate from the actual implementation where the
implementation seems backwards for some reason.


### Overview

1. From a few basic parameters we construct a quest outline that specifies the
   complexity of the dungeon we want to generate.
2. From the quest outline we construct an action sequence that's basically a
   recipie for constructing a dungeon of the desired complexity.


### Quest outline generation

A quest outline is a representation of the actions to take when generating a
dungeon of a certain complexity.

The quest outline factory is a function from a tuple (num-keys: uint,
num-fairies: uint, num-cul-de-sacs: uint, treasures: [treasure-name]) to a
dependency graph.

Each node in the dependency graph represents a level generation action.
Each arc in the dependency graph represents the requirement for one level
generation action to happen before another, i.e. the former one depends on the
latter.

There are a number of invariants that hold for all quest outlines.
* The following actions always exist:
  * One Boss action (This represents placing of the boss room
  * One Treasure("bigkey") action
  * One Treasure("map") action
  * One HideTreasures action (This represents marking of a subset of the
    previously placed treasures as hidden behind a puzzle.)
  * One Compass action
  * `num-keys` LockedDoor actions (Each representing the placing of a single
     locked door
  * `num-keys` SmalleKey actions
  * `num-fairies` Fairy actions (This represents the placing of `num-
  * `num-cul-de-sacs` CulDeSac actions
  * For each element in the treasures list:
    * One BigChest action (Represents the big chest for this item.)
    * One Obstacles action (Represents the placing of obstacles for this item.)
* The Bigkey action depends on the Boss action.
* The Compass action depends on the HideTreasures action. (This ensures that the
  compass is never hidden behind a puzzle.)
* Each Obstacles action depends on the Boss action.
* Each BigChest action depends on its corresponding Obstacles action.
* If the treasure "bombscounter" is in the treasures list:
  * The Obstacle(VeryWeakWall) action depends on the Obstacle(WeakWall) action.
    (This ensures that no very weak walls are placed behind weak walls.)
  * The Treasure("map") action depends on the Obstacle(VeryWeakWall) action.
    (This ensures that the map is never placed behind a bomb-door.)
* All LockedDoor actions depend on each other in a chain.
* The first LockedDoor action in the chain depends on the Treasure("bigkey")
  action. TODO: say something about this.
* All SmallKey actions depend on each other in a chain.
* The first SmallKey action in the chain depends on the last LockedDoor action.
  (This ensures that you can never deadlock yourself by having the last small
  key together with the big key behind the last locked door. In fact all small
  keys are accessible without opening any locked doors at all.)


### Action sequence generation

An action sequence is a list of actions to take when generating a dungeon.

The action sequence factory is a function from a tuple (quest-outline, rng) to
an action sequence.
The returned sequence is a topological sort of the quest outline.
The quest outline is traversed randomly with weights that favor depth first over
breadth first.

1. Create an empty result list.

2. Each action in the quest outline is assigned the weight of 1 plus the sum of
   the weights of all its incoming dependencies.

3. While the quest outline is non-empty:
   1. From the actions in the quest outline that have no incoming dependencies,
      pick one at random according to their weights.
   2. Remove all dependencies going out from this action.
   3. Remove this action from the quest outline.
   4. Append this action to the result list.

4. Return the result list.


## Appendix A: Treasures

Treasures are items that you get in big chests.
For each item there is a set of obstacle types that are unlocked by this item
and this item alone.

TODO: List all available treasures

TODO: For each treasure, list its set of obstacle types