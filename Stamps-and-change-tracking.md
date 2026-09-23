# Stamps and change tracking

A `Stamp` is a revision token for observing changes to a component. It is not a wall-clock time and does not promise chronological ordering. Compare tokens for equality:

```csharp
if (previousStamp != currentStamp)
{
    RefreshDerivedState();
}
```

## Read one component stamp

```csharp
if (world.TryGetComponentStamp(entity, positionId, out Stamp stamp))
{
    SaveStamp(entity, stamp);
}
```

Use the explicit ID when the registration matters. Typed lookup can select a type's primary registration.

## Iterate stamps for a query

Stamp iteration receives revision tokens instead of component values:

```csharp
world.ForEachStamp<Health>(in query,
    static (in Stamp stamp) => Observe(stamp));

world.ForEachEntityStamp<Health>(in query,
    static (Entity entity, in Stamp stamp) => Observe(entity, stamp));
```

For ID-selected registrations:

```csharp
world.ForEachEntityStamp(entities, in query, healthId,
    static (Entity entity, in Stamp stamp) => Observe(entity, stamp));
```

The complete family mirrors normal iteration: query-wide or entity-list target, optional query after a list, type and ID selection, optional context, delegate or functor, and optional parallel worker count.

Stamp callbacks accept `in Stamp` or `ref readonly Stamp` and are read-only. They do not mark components written.

## When to use stamps

Use stamps when a consumer needs a compact change token but does not need the component value. If the system needs current data, use ordinary `ForEach` and request the component row. Read the [stamp contract](https://github.com/Artromskiy/DeltaECS/blob/main/docs/src/DeltaECS/Stamps/README.md) for exact update semantics.
