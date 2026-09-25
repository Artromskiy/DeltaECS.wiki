# Components, Tags and Queries

Queries select entities by the components and tags they have. The typed query methods require the `DeltaECS.Generators` package.

## Register components

You can register components like this:
```csharp
var layouts = new ComponentLayoutRegistry();

layouts.Register<Position>(new SchemaId(1));
layouts.Register<Health>(new SchemaId(2));
layouts.Register<Human>(new SchemaId(3));
layouts.Register<Dead>(new SchemaId(4));
layouts.Register<Escaped>(new SchemaId(5));
layouts.Register<Armed>(new SchemaId(6));
layouts.Register<Berserk>(new SchemaId(7));

using var world = new World(layouts);
```

## Create and modify a query

Start with a query, then add filters to it. Each call returns a new `Query`; you can continue modifying it with either generic or `ComponentId` forms.
```csharp
Query humans = world.WhereAll<Position, Health, Human>();

Query survivingHumans = humans
    .WhereNone<Dead, Escaped>();

Query armedSurvivors = survivingHumans
    .WhereAny<Armed, Berserk>();
```

`WhereAll` requires every listed component. `WhereNone` excludes entities with any listed component. `WhereAny` requires at least one component from the combined `Any` filter.

## Use long component lists

You can add as many components to a filter as you need. For example, if these types are registered in the world:
```csharp
Query detailedQuery = world.WhereAll<
    Position, Rotation, Scale, Velocity, AngularVelocity,
    Health, Mana, Team, Human, Visible, Selected, NetworkId>();
```

## Filter by `ComponentId`

A `ComponentId` lets you select a specific registration. This is useful when one CLR type is registered more than once—for example, to represent separate `float` values such as health, mana, damage, and stamina:
```csharp
ComponentId positionId = layouts.Register<Position>(new SchemaId(1));
ComponentId healthId = layouts.Register<float>(new SchemaId(20));
ComponentId manaId = layouts.Register<float>(new SchemaId(21));
ComponentId damageId = layouts.Register<float>(new SchemaId(22));
ComponentId staminaId = layouts.Register<float>(new SchemaId(23));
ComponentId armorId = layouts.Register<float>(new SchemaId(24));
ComponentId shieldId = layouts.Register<float>(new SchemaId(25));
ComponentId speedId = layouts.Register<float>(new SchemaId(26));
ComponentId accelerationId = layouts.Register<float>(new SchemaId(27));
ComponentId rangeId = layouts.Register<float>(new SchemaId(28));
ComponentId massId = layouts.Register<float>(new SchemaId(29));
ComponentId energyId = layouts.Register<float>(new SchemaId(30));
ComponentId regenerationId = layouts.Register<float>(new SchemaId(31));
ComponentId deadId = layouts.Register<Dead>(new SchemaId(4));
ComponentId escapedId = layouts.Register<Escaped>(new SchemaId(5));
ComponentId armedId = layouts.Register<Armed>(new SchemaId(6));
ComponentId berserkId = layouts.Register<Berserk>(new SchemaId(7));
```

The query methods accept `ComponentId` values directly:
```csharp
Query selectedById = world
    .WhereAll(positionId, healthId)
    .WhereNone(deadId, escapedId)
    .WhereAny(armedId, berserkId);
```

You can also mix ID-based and generic filters while extending the same query:
```csharp
Query mixed = world
    .WhereAll(positionId, healthId)
    .WhereNone<Dead, Escaped>()
    .WhereAny(armedId, berserkId);
```

The ID-based API also supports long query filters, just like the generic API:
```csharp
Query detailedById = world
    .WhereAll(
        healthId, manaId, damageId, staminaId, armorId, shieldId,
        speedId, accelerationId, rangeId, massId, energyId, regenerationId)
    .WhereNone(deadId, escapedId)
    .WhereAny(armedId, berserkId);
```

## Tags

An empty non-primitive struct is automatically treated as a data-less tag when registered:
```csharp
public struct Position
{
    public float X;
}

public struct Dead { }

layouts.Register<Position>(new SchemaId(1));
layouts.Register<Dead>(new SchemaId(4));

Entity entity = world.Create<Position>();
world.Add<Dead>(entity);

bool isDead = world.Has<Dead>(entity);
Query alivePositions = world
    .WhereAll<Position>()
    .WhereNone<Dead>();
```

Tag filtering is as fast as filtering by regular components. Adding or removing a tag can be orders of magnitude faster than changing data components because it does not move component data between archetypes.