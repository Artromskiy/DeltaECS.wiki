# Queries and tags

A `Query` describes component composition in one `World`. It is reusable: executing it later selects the entities that currently match. It is not a stored snapshot of entity handles.

## Compose `All`, `Any` and `None`

```csharp
Query actors = world
    .WhereAll<Position, Health, Human>()
    .WhereNone<Dead, Escaped>()
    .WhereAny<Armed, Berserk>();
```

- `WhereAll<A, B>()` requires both `A` and `B`.
- `WhereAny<A, B>()` requires one or more of `A` or `B`.
- `WhereNone<A, B>()` excludes any entity that contains either component.

The first factory starts from `World`; every later factory extends the returned `Query` and returns another query handle. The `Any` set is shared across calls, so chaining `WhereAny<A>().WhereAny<B>()` means at least one of `A` or `B`.

## Use tags for composition

A tag is a registered value type with no instance fields. It represents a fact about an entity without storing a per-entity data value.

```csharp
public struct Dead { }
public struct Selected { }

ComponentId deadId = layouts.RegisterTag<Dead>(new SchemaId(20));
ComponentId selectedId = layouts.RegisterTag<Selected>(new SchemaId(21));
```

Add, check and remove the tag with the regular component APIs:

```csharp
world.Add<Dead>(entity);
bool isDead = world.Has<Dead>(entity);
world.Remove<Dead>(entity);
```

Use the tag in a query even if the iteration callback does not need a component value for it:

```csharp
Query activePositions = world
    .WhereAll<Position, Selected>()
    .WhereNone<Dead>();

world.ForEach<Position>(in activePositions,
    static (ref Position position) => position.X += 1);
```

The query selects only entities with `Selected` and without `Dead`; the callback receives only `Position`.

## Query by runtime registration IDs

When the desired registration is selected at runtime, use `ComponentId` factories:

```csharp
Query visible = world
    .WhereAll(positionId, visibilityId)
    .WhereNone(hiddenId)
    .WhereAny(playerOwnedId, alliedId);
```

These methods use the same query names and chaining model as typed factories. Use typed factories for stable compile-time component sets; use IDs when registration selection is data-driven or when one CLR type has multiple registrations.

## Avoid an `Any`/callback mismatch

A query requiring `WhereAny<Position, Velocity>()` can match an entity that has only `Position` or only `Velocity`. A callback that requests both rows is therefore not valid for every match. Either narrow the query with `WhereAll<Position, Velocity>()`, or use separate queries/callbacks for the different archetypes.

## Add a value predicate

Composition filters test whether an entity has components. `Where` adds a read-only predicate over the values in a query:

```csharp
var depleted = world.Where(in actors,
    static (in Health health) => health.Value <= 0);

int destroyed = depleted.Destroy();
```

Use `WhereEntity` when the predicate needs identity:

```csharp
int marked = world.WhereEntity(in actors,
        static (Entity entity, in Health health) =>
            health.Value <= 0 && ShouldRespawn(entity))
    .Add<Dead>();
```

Predicates use `in` or `ref readonly` component parameters. They do not mutate component values. See [Structural operations](Structural-operations) for the immediate terminal behavior.
