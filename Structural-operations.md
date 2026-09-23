# Structural operations

Structural methods change an entity's component set or lifetime. They apply immediately before returning.

## Targets

The same operations can target one entity, an entity list, or every entity matched by a query:

```csharp
world.Add<Dead>(entity);
world.Remove<Dead>(entity);
world.Destroy(entity);

int added = world.Add<Dead>(entities);
int removed = world.Remove<Dead>(entities);
int destroyed = world.Destroy(in deadEntities);
```

Batch methods return the number of entities changed. Removing a component keeps the entity alive; destroying an entity invalidates its handle.

## Add default or explicit values

A no-value `Add` gives new component rows their default value:

```csharp
world.Add<Position, Velocity>(entity);
world.Add<Position>(entities);
```

To initialize multiple components on one entity in one call, pass values:

```csharp
world.Add(entity,
    new Weapon { Id = equippedWeapon },
    new Damage { Value = baseDamage },
    new Attack { Cooldown = 0 });
```

For a runtime-selected registration, pass its ID:

```csharp
world.Add(entity, velocityId, new Velocity { X = 3 });
world.Add(entities, velocityId);
world.Add(in query, velocityId);
```

## Set an existing component

`Set<T>` replaces an existing component value. It does not add a missing component and fails fast when the entity is stale or lacks the requested component:

```csharp
world.Set(entity, new Position { X = 10, Y = 4 });

if (!world.Has<Velocity>(entity))
{
    world.Add(entity, new Velocity { X = 1 });
}
```

Use `TryGet` for optional reads. `Add` is the operation that introduces a missing component.

## Create entities

Create a single entity with default-initialized rows:

```csharp
Entity entity = world.Create<Position, Velocity>();
```

Create a batch and retain the handles in caller-owned storage:

```csharp
Span<Entity> output = stackalloc Entity[256];
int count = world.Create<Position, Velocity>(output.Length, output);
```

If handles are not needed, omit the output span:

```csharp
int count = world.Create<Position, Velocity>(256);
```

Runtime IDs precede count and output:

```csharp
int countById = world.Create(positionId, velocityId, 256, output);
```

## Query-wide `Where` terminals

`Where` filters query matches by component values, then applies one terminal:

```csharp
int destroyed = world.Where(in query,
        static (in Health health) => health.Value <= 0)
    .Destroy();

int marked = world.Where(in query,
        static (in Health health) => health.Value <= 0)
    .Add<Dead>();

int removed = world.Where(in query,
        static (in Health health) => health.Value <= 0)
    .Remove<Alive>();
```

Use `WhereEntity` when the predicate also needs `Entity`. Predicates are read-only; use terminal `ForEach`/`ForEachEntity` for component mutation.

The intermediate view is stack-only and does not retain a command. A structural terminal closes its query scope, then performs the ordinary immediate structural operation before returning. Structural terminals cannot be called from inside another active traversal callback.

## Do not structurally mutate inside an iteration

Complete an active `ForEach` traversal before calling `Add`, `Remove`, `Create` or `Destroy`. Structural changes can move entities between archetypes, so the runtime rejects unsafe reentrant structural access. Collect the entity handles in your own data structure and apply a batch after the traversal, or express the selection as a `Where` view with a structural terminal.
