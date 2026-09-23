# API grammar

DeltaECS generated API families share a common ordering for target, query, component selection, context, callback and options. This page is a human-readable counterpart to the repository's [canonical API grammar](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md).

## Symbols

| Symbol | Meaning |
| --- | --- |
| `T...` | One or more CLR component types |
| `I...` | Positional `ComponentId` registrations |
| `e` | One `Entity` |
| `E` | `ReadOnlySpan<Entity>` or entity array |
| `Q` | `Query` |
| `C` | Caller-supplied callback context |
| `A` | Delegate or lambda callback |
| `F` | Struct functor |
| `V...` | Component values corresponding to component types |
| `N` | Entity count |
| `O` | Caller-owned `Span<Entity>` output |
| `W` | Requested worker count |

## Argument order

```text
target(e | E)?, query(Q)?, component types(T... or inferred)?,
registrations(I...)?, context(C)?, callback(A | F)?, values(V...)?, options(N | O | W)?
```

`T...` determines the CLR types passed to a component callback. `I...` optionally selects a particular registration for each callback row. If IDs are omitted, generic forms use the primary registration. If types can be inferred from the callback, the non-generic forms can take IDs directly.

`Q` is required for a world-wide query. It is optional after `E`, because an entity list already specifies candidate entities and a query may be added as another filter.

## Iteration

```csharp
world.ForEach<T...>(in query, callback);
world.ForEach<T...>(in query, id1, id2, callback);
world.ForEach(in query, id1, id2, callback);

world.ForEach<T...>(entities, in query, callback);
world.ForEach<T...>(entities, in query, id1, id2, callback);
world.ForEach(entities, in query, id1, id2, callback);
```

Each of these has a `ForEachEntity` counterpart. `ForEachEntity` adds the current `Entity` as the first row argument in the callback, followed by component rows. It also supports an entity-only callback with no component selector.

The parallel family appends `workerCount` after callback:

```csharp
world.ForEachParallel<T...>(in query, callback, workerCount: 4);
world.ForEachParallel<T...>(in query, id1, id2, callback, workerCount: 4);
world.ForEachEntityParallel<T...>(entities, in query, id1, id2, callback, workerCount: 4);
```

Delegate forms and functor forms follow the same argument order. A context, when present, is passed before the callback.

## Stamps

The stamp family mirrors query/entity-list, component selector, context, callback and worker ordering:

```csharp
world.ForEachStamp<T...>(in query, callback);
world.ForEachEntityStamp<T...>(in query, callback);
world.ForEachStamp(in query, id1, id2, callback);
world.ForEachEntityStamp(entities, in query, id1, id2, callback);
world.ForEachStampParallel<T...>(in query, callback, workerCount: 4);
world.ForEachEntityStampParallel(entities, in query, id1, id2, callback, workerCount: 4);
```

Stamp callbacks receive `in Stamp` or `ref readonly Stamp`. The entity-aware forms receive `Entity` first. Stamp iteration is read-only.

## Structural operations

```csharp
world.Add<T...>(entityOrEntitiesOrQuery, id1, id2);
world.Remove<T...>(entityOrEntitiesOrQuery, id1, id2);
world.Destroy(entityOrEntitiesOrQuery);

world.Add(entity, value1, value2);
world.Set(entity, value1, value2);

world.Create<T...>(count, output);
world.Create<T...>(id1, id2, count, output);
world.Create(id1, id2, count, output);
```

For an explicit-ID create call, IDs come before count and output. Omitting the output span creates entities without retaining their handles.

## Query factories

```csharp
var query = world
    .WhereAll<Position, Health>()
    .WhereNone<Dead>()
    .WhereAny<Armed, Berserk>();
```

`WhereAll` adds to the required set, `WhereNone` to the excluded set, and `WhereAny` to the shared optional set. Each call returns a `Query`; only the first call is made on `World`, and subsequent calls extend the previous `Query`. The same names accept positional `ComponentId` values.

## Predicate view

```csharp
world.Where(in query, predicate).Destroy();
world.WhereEntity(in query, predicate).Add<Dead>();
world.Where(in query, predicate).ForEach(callback);
world.WhereEntity(in query, predicate).ForEachEntity(callback);
```

`Where` predicates receive selected components as `in` or `ref readonly`; `WhereEntity` also receives the current `Entity` as the first predicate parameter. The view is stack-only, and each terminal completes synchronously inside the terminal call.

## Zero-arity

Ordinary `ForEach` and stamp iteration need at least one component selector. `ForEachEntity` may omit a component selector because the callback still receives the current entity. The generator package documents the intentional zero-arity anchor methods and their failure behavior.
