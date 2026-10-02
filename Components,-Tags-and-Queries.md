# Components, Tags and Queries

The arena contains different kinds of information. A unit's position and health change over time, while its race or current status often matters only as a yes/no fact. Components hold the data; tags describe membership; queries assemble both into the group a system should process.

## Register the unit's components

These are the data and marker types used throughout the examples:

```csharp
using System;
using Delta.ECS;

public struct Position { public float X; public float Y; }
public struct Velocity { public float X; public float Y; }
public struct Acceleration { public float X; public float Y; }
public struct SpeedScale { public float Value; }
public struct Health { public float Value; }
public struct Armor { public float Value; }
public struct Mana { public float Value; }
public struct Weapon { public int Damage; }
public struct AttackCooldown { public float Seconds; }
public struct Target { public Entity Value; }
public struct Damage { public int Value; }
public struct SpeedBoost { public float Seconds; }

public struct Goblin { }
public struct Dwarf { }
public struct Elf { }
public struct Human { }
public struct Golem { }
public struct Recruitable { }
public struct KnockedOut { }
public struct Defeated { }
public struct Melee { }
public struct Ranged { }
public struct Visible { }
public struct Selected { }
public struct OnGround { }
public struct Armed { }
```

Register component types before creating entities that use them. For ordinary typed code, you can ignore the returned IDs:

```csharp
var layouts = new ComponentLayoutRegistry();

layouts.Register<Position>(new SchemaId(1));
layouts.Register<Velocity>(new SchemaId(2));
layouts.Register<Acceleration>(new SchemaId(3));
layouts.Register<SpeedScale>(new SchemaId(4));
layouts.Register<Health>(new SchemaId(5));
layouts.Register<Armor>(new SchemaId(6));
layouts.Register<Mana>(new SchemaId(7));
layouts.Register<Weapon>(new SchemaId(8));
layouts.Register<AttackCooldown>(new SchemaId(9));
layouts.Register<Target>(new SchemaId(10));

layouts.Register<Goblin>(new SchemaId(20));
layouts.Register<Dwarf>(new SchemaId(21));
layouts.Register<Elf>(new SchemaId(22));
layouts.Register<Human>(new SchemaId(23));
layouts.Register<Golem>(new SchemaId(24));
layouts.Register<Recruitable>(new SchemaId(25));
layouts.Register<KnockedOut>(new SchemaId(26));
layouts.Register<Defeated>(new SchemaId(27));
layouts.Register<Melee>(new SchemaId(28));
layouts.Register<Ranged>(new SchemaId(29));
layouts.Register<Visible>(new SchemaId(30));
layouts.Register<Selected>(new SchemaId(31));
layouts.Register<OnGround>(new SchemaId(32));

using var typedWorld = new World(layouts);
```

## Build the group a system needs

Suppose the next combat pass should consider living melee recruits from several races. WhereAll lists what every candidate must have, WhereAny lists acceptable alternatives, and WhereNone excludes disqualifying states:

```csharp
Query meleeRecruits = typedWorld
    .WhereAll<Position, Health, Weapon, Recruitable, Melee>()
    .WhereAny<Goblin, Dwarf, Elf>()
    .WhereNone<KnockedOut, Defeated>();
```

This query means: the entity has position, health, a weapon, recruitable status, and the melee role; it is a goblin, dwarf, or elf; and it is neither knocked out nor defeated. Each call returns a new Query, so the base selection can be extended for another system:

```csharp
Query rangedRecruits = typedWorld
    .WhereAll<Position, Health, Weapon, Recruitable, Ranged>()
    .WhereNone<KnockedOut, Defeated>();

Query allRecruits = typedWorld
    .WhereAll<Position, Health, Recruitable>()
    .WhereNone<KnockedOut, Defeated>();
```

Use WhereAny for one shared set of alternatives. Chaining another WhereAny adds more alternatives to that same set; it does not create a separate “one from each group” condition.

## Use long typed filters when the whole composition matters

A specialized system can require a longer component list. List every property its callback depends on; the generator emits the matching arity used by the project:

```csharp
Query fullyEquippedGoblins = typedWorld.WhereAll<
    Position, Velocity, Acceleration, Health, Mana, Armor,
    Weapon, AttackCooldown, Target, Goblin, Melee, Recruitable,
    Visible, Selected, OnGround>();
```

This is useful when a system needs a precise unit shape—for example, when applying a formation bonus only to selected goblins that can move, fight, carry mana, and stand on the arena floor. You do not need to hand-write an arity-specific query implementation.

## Select repeated component types with ComponentId

Most code can use component types directly. Use ComponentId when the same CLR type is registered more than once, such as two independent float values for health and stamina. Keep these IDs from Register<T> when setting up the world:

```csharp
var idLayouts = new ComponentLayoutRegistry();

ComponentId positionId = idLayouts.Register<Position>(new SchemaId(101));
ComponentId healthId = idLayouts.Register<Health>(new SchemaId(102));
ComponentId healthValueId = idLayouts.Register<float>(new SchemaId(103));
ComponentId staminaValueId = idLayouts.Register<float>(new SchemaId(104));
ComponentId knockedOutId = idLayouts.Register<KnockedOut>(new SchemaId(105));

idLayouts.Register<Velocity>(new SchemaId(106));
idLayouts.Register<Acceleration>(new SchemaId(107));
idLayouts.Register<SpeedScale>(new SchemaId(108));
idLayouts.Register<Armor>(new SchemaId(109));
idLayouts.Register<Mana>(new SchemaId(110));
idLayouts.Register<Weapon>(new SchemaId(111));
idLayouts.Register<AttackCooldown>(new SchemaId(112));
idLayouts.Register<Target>(new SchemaId(113));
idLayouts.Register<Damage>(new SchemaId(114));
idLayouts.Register<SpeedBoost>(new SchemaId(115));

idLayouts.Register<Goblin>(new SchemaId(120));
idLayouts.Register<Dwarf>(new SchemaId(121));
idLayouts.Register<Elf>(new SchemaId(122));
idLayouts.Register<Human>(new SchemaId(123));
idLayouts.Register<Golem>(new SchemaId(124));
idLayouts.Register<Recruitable>(new SchemaId(125));
idLayouts.Register<Defeated>(new SchemaId(126));
idLayouts.Register<Melee>(new SchemaId(127));
idLayouts.Register<Ranged>(new SchemaId(128));
idLayouts.Register<Visible>(new SchemaId(129));
idLayouts.Register<Selected>(new SchemaId(130));
idLayouts.Register<OnGround>(new SchemaId(131));
idLayouts.Register<Armed>(new SchemaId(132));

using var world = new World(idLayouts);
```

The query can require both float registrations. Passing one ReadOnlySpan<ComponentId> works across language versions, including C# 9:

```csharp
ReadOnlySpan<ComponentId> resourceIds =
    stackalloc ComponentId[] { positionId, healthValueId, staminaValueId };
ReadOnlySpan<ComponentId> excludedTags =
    stackalloc ComponentId[] { knockedOutId };

Query resourceCarriers = world
    .WhereAll(resourceIds)
    .WhereNone(excludedTags);
```

With C# 13 params collections, the same IDs can be written positionally:

```csharp
Query resourceCarriers = world
    .WhereAll(positionId, healthValueId, staminaValueId)
    .WhereNone(knockedOutId);
```

ID-based and typed filters can be mixed when that makes the intent clearer:

```csharp
ReadOnlySpan<ComponentId> resourceIds =
    stackalloc ComponentId[] { positionId, healthValueId, staminaValueId };

Query goblinResources = world
    .WhereAll(resourceIds)
    .WhereNone<Goblin, KnockedOut>();
```

For fixed component types, the generic form is usually easier to read. IDs are valuable when one CLR type represents several independently selected values, such as health, stamina, damage, or mana. This ID-based world is also used by the structural mutation and iteration examples that follow.

## Use tags for membership, components for values

An empty non-primitive struct is automatically a tag when registered. A tag answers a membership question; it does not store a value to read:

```csharp
Entity scout = typedWorld.Create<Goblin, Position>();
bool isGoblin = typedWorld.Has<Goblin>(scout);

Query activeScouts = typedWorld
    .WhereAll<Goblin, Position>()
    .WhereNone<KnockedOut>();
```

A tag is a good fit for “is a goblin,” “is recruited,” or “is knocked out.” Use a data component when the system needs a value, such as Health.Value, a timer, or the unit's current target. Tag filters work in the same query builder as data components, and adding or removing a tag does not move the entity's component data rows.

Continue with [Create, Add, Remove, Destroy](Create,-Add,-Remove,-Destroy) to see when those memberships change. To return to setup, see [Quick start](Quick-start).
