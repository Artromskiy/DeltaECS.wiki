# Components, Tags and Queries

Register component types with a world, then build queries to select entities by the registrations they have or do not have.

## Register components

Define the component types used by the example:

```csharp
public struct Position { public float X; public float Y; }
public struct Health { public float Value; }
public struct Dead { }
public struct Armed { }
public struct Berserk { }
public struct Visible { }
```

Register them with the world:

```csharp
using var world = new World();

world.Layouts.Register<Position>(new SchemaId(1));
world.Layouts.Register<Health>(new SchemaId(2));
world.Layouts.Register<Dead>(new SchemaId(3));
world.Layouts.Register<Armed>(new SchemaId(4));
world.Layouts.Register<Berserk>(new SchemaId(5));
world.Layouts.Register<Visible>(new SchemaId(6));
```

## Build and chain queries

Use `WhereAll` for components an entity must have, `WhereNone` for components it must not have, and `WhereAny` for a group where at least one component must be present:

```csharp
Query combatants = world
    .WhereAll<Position, Health>()
    .WhereNone<Dead>()
    .WhereAny<Armed, Berserk>();
```

Each call returns a new `Query`, so you can continue a chain from the world or from an existing query. For example:

```csharp
Query visibleCombatants = combatants.WhereAll<Visible>();
```

Once your project registers the component types it uses, a filter can include as many component types as needed:

```csharp
Query detailed = world.WhereAll<
    Position, Rotation, Scale, Velocity, AngularVelocity,
    Health, Mana, Team, Human, Visible, Selected, NetworkId>();
```

## Select registrations with ComponentId

A CLR type can be registered more than once. This is useful when several values share the same storage type but represent different data. Keep the returned `ComponentId` to select each registration:

```csharp
ComponentId healthId = world.Layouts.Register<float>(new SchemaId(101));
ComponentId manaId = world.Layouts.Register<float>(new SchemaId(102));
ComponentId damageId = world.Layouts.Register<float>(new SchemaId(103));
ComponentId staminaId = world.Layouts.Register<float>(new SchemaId(104));
ComponentId armorId = world.Layouts.Register<float>(new SchemaId(105));
ComponentId shieldId = world.Layouts.Register<float>(new SchemaId(106));
ComponentId speedId = world.Layouts.Register<float>(new SchemaId(107));
ComponentId accelerationId = world.Layouts.Register<float>(new SchemaId(108));
ComponentId rangeId = world.Layouts.Register<float>(new SchemaId(109));
ComponentId massId = world.Layouts.Register<float>(new SchemaId(110));
ComponentId energyId = world.Layouts.Register<float>(new SchemaId(111));
ComponentId regenerationId = world.Layouts.Register<float>(new SchemaId(112));
```

Pass IDs to the same query methods when you need to target specific registrations. Generic and `ComponentId` forms can be mixed in one chain:

```csharp
Query selectedById = world
    .WhereAll(healthId, manaId)
    .WhereNone<Dead>()
    .WhereAny<Armed, Berserk>();
```

ID filters also support long lists:

```csharp
Query detailedById = world.WhereAll(
    healthId, manaId, damageId, staminaId, armorId, shieldId,
    speedId, accelerationId, rangeId, massId, energyId, regenerationId);
```

## Tags

An empty, non-primitive struct is automatically treated as a tag when registered. Tags have no component data; they represent whether an entity belongs to a category. Use the same generic API to add, check, remove, and filter by a tag:

```csharp
Entity entity = world.Create();
world.Add(entity, new Position { X = 10f, Y = 4f }, new Health { Value = 0f });

world.Add<Dead>(entity);
if (world.Has<Dead>(entity))
{
    world.Remove<Dead>(entity);
}

Query living = world
    .WhereAll<Position>()
    .WhereNone<Dead>();
```

Tag filtering is as fast as filtering by ordinary components. Adding or removing a tag can be orders of magnitude faster than changing a data component because it does not move component data between archetypes.