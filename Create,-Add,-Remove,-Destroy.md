# Create, Add, Remove, and Destroy

Structural mutations change the component registrations an entity owns. `Create` chooses the initial component set, `Add` and `Remove` change it, and `Destroy` removes the entity from the world.

## Create entities

`Create<T...>` creates one entity with the specified components, initialized to their default values. Its batch forms create a requested number of entities, optionally storing their handles in a `Span<Entity>`.
```csharp
Entity player = world.Create<Position, Health>();

Span<Entity> enemies = stackalloc Entity[128];
int createdWithHandles = world.Create<Position, Health>(enemies.Length, enemies);

int createdWithoutHandles = world.Create<Enemy, Position>(128);
```

You can also select registrations with `ComponentId`. For example, separate registrations of `float` can represent health and stamina:
```csharp
ComponentId healthId = layouts.Register<float>(new SchemaId(20));
ComponentId staminaId = layouts.Register<float>(new SchemaId(21));

Entity defaultStats = world.Create(healthId, staminaId);
Entity initializedHealth = world.Create<float>(healthId, 100f);
Entity initializedStats = world.Create<float, float>(
    healthId, staminaId,
    100f, 75f);
```

The multi-component value form creates one entity. The positions of the `ComponentId` arguments and values correspond to the component type arguments.

## Add components

For one entity, pass component values directly. The generated multi-value overload adds several components in one call.
```csharp
Entity mover = world.Create<Position>();

world.Add<Velocity, Health>(
    mover,
    new Velocity { X = 1f, Y = 0f },
    new Health { Value = 100f });
```

To initialize specific registrations, pass their `ComponentId` values before the component values:
```csharp
Entity agent = world.Create<Position>();
world.Add<float, float>(agent, healthId, staminaId, 100f, 60f);
```

You can also add components to an entity span or array. The same forms accept a `ReadOnlySpan<Entity>` or an `Entity[]`. When passing values, each entity receives the values for components it does not already have; existing components are left unchanged.
```csharp
Span<Entity> candidates = stackalloc Entity[128];
world.Create<Position>(candidates.Length, candidates);

int addedWithValues = world.Add<Velocity, Health>(
    candidates,
    new Velocity { X = 1f, Y = 0f },
    new Health { Value = 100f });

Span<Entity> candidatesById = stackalloc Entity[128];
world.Create<Position>(candidatesById.Length, candidatesById);

int addedWithValuesById = world.Add<float, float>(
    candidatesById,
    healthId, staminaId,
    100f, 60f);
```

To add components to every entity matching a query, use the query overload:
```csharp
Query moving = world.WhereAll<Position, Velocity>();

int addedByType = world.Add<Stamina>(in moving);
int addedById = world.Add<float>(in moving, staminaId);
```

Choose the typed or ID-based form according to how the component is registered.

## Remove components

Remove a component from one entity, an entity span or array, or every entity matching a query.
```csharp
bool removedFromEntity = world.Remove<Velocity>(mover);
int removedFromList = world.Remove<Health>(enemies);

Query exhausted = world.WhereAll<Position, Stamina>();
int removedFromQuery = world.Remove<Stamina>(in exhausted);
```

For a specific registration, pass its `ComponentId`:
```csharp
int removedByIdFromList = world.Remove<float>(enemies, staminaId);
int removedByIdFromQuery = world.Remove<float>(in exhausted, staminaId);
```

## Destroy entities

`Destroy` accepts one entity, an entity span or array, or a query.
```csharp
bool destroyedOne = world.Destroy(mover);
int destroyedFromList = world.Destroy(enemies);

Query abandoned = world.WhereAll<Abandoned>();
int destroyedFromQuery = world.Destroy(in abandoned);
```

Single-entity operations return `bool`. Operations on an entity span, array, or query return the number of entities changed.

## Reuse one CLR type for different registrations

A `ComponentId` distinguishes registrations even when they share the same CLR type. For example, one empty marker type can represent different roles:
```csharp
public struct Marker { }

ComponentId playerMarkerId = layouts.Register<Marker>(new SchemaId(40));
ComponentId bossMarkerId = layouts.Register<Marker>(new SchemaId(41));

Entity player = world.Create(playerMarkerId);
world.Add<Marker>(player, bossMarkerId);

bool hasBossMarker = world.Has<Marker>(player, bossMarkerId);
world.Remove<Marker>(player, bossMarkerId);

Query bosses = world.WhereAll(bossMarkerId);
int removedBossMarkers = world.Remove<Marker>(in bosses, bossMarkerId);
```

The entity can own both registrations of `Marker`; each operation selects the intended one by its ID.

## Batch additions

When adding several components to many entities, use one variadic call instead of a separate batch operation for each component. The generated typed form and the `ComponentId` form apply the component set together and are much faster than sequential batch additions. Both forms can initialize the added components with values, as shown above.
```csharp
int addedByType = world.Add<Armor, Shield>(in candidates);

ReadOnlySpan<ComponentId> additions =
    stackalloc ComponentId[] { armorId, shieldId };

int addedById = world.Add(in candidates, additions);
```

Use the typed or ID-based form according to how those registrations are represented.