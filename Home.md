# DeltaECS Wiki

This guide follows one small game idea: a clockwork arena where goblins, dwarves, humans, elves, and golems join a squad, move together, fight automatically, and can be recruited or knocked out.

Each page answers a gameplay question and then shows the DeltaECS operation behind it:

1. [Quick start](Quick-start) — create and move one arena scout.
2. [Components, Tags and Queries](Components,-Tags-and-Queries) — describe units and select the squad that can act.
3. [Create, Add, Remove, Destroy](Create,-Add,-Remove,-Destroy) — recruit, equip, mark, remove, and despawn units.
4. [Entity Component Iteration](Entity-Component-Iteration) — update movement, find targets, and reuse one generic functor for runtime-selected component types.

The examples adapt patterns from real games and ECS samples to this fictional setting:

- The official [Squad Busters battle guide](https://support.supercell.com/squad-busters/en/articles/battles-in-squad-busters.html) describes recruiting units, fusing duplicate picks, and automatic attacks. Here those ideas become recruiting fantasy races, combining clockwork upgrades, and iterating over fighters in range.
- Unity's [DOTS Boids sample](https://github.com/Unity-Technologies/EntityComponentSystemSamples/blob/master/EntitiesSamples/Assets/Boids/Scripts/BoidSystem.cs) separates moving agents, targets, and obstacles, then updates movement from their positions. The tutorial adapts that data/query approach to squad movement.
- The [Bevy ECS guide](https://github.com/bevyengine/bevy/blob/main/examples/ecs/ecs_guide.rs) shows how a query combines components for one behavior, such as reading a player while updating a score and streak. The iteration page adapts that pattern to arena combat.

These links explain the inspiration; the code in this wiki uses DeltaECS and does not require those projects.
