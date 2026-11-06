# Iteration

Use variadic `ForEach` for known component accesses; use `ForEachEntity` when
the handler also needs identity. Examples reuse [Quick start](Quick-start).

```csharp
world.ForEach(in moving,
    static (ref Position position, in Velocity velocity) =>
        position.Value += velocity.Value).Invoke();

world.ForEachEntity(in moving,
    static (EntityRef entity, ref Position position, in Velocity velocity) =>
    {
        position.Value += velocity.Value;
        Console.WriteLine(entity.Index);
    }).Invoke();
```

Receive known components as parameters instead of fetching them again through
`EntityRef`. Zero-arity `ForEachEntity` is appropriate for identity-only or
optional/dynamic accesses. `EntityRef` is borrowed for the callback only;
convert it to `Entity` before retaining it.

## State and functors

```csharp
var move = new Move(0.5f);
var operation = world.ForEach(in moving, ref move);
operation.Invoke(ref move);

public readonly record struct Move(float DeltaTime) : IForEach
{
    public void Invoke(ref Position position, in Velocity velocity) =>
        position.Value += velocity.Value * DeltaTime;
}
```

`in` / `ref readonly` reads without copying; `ref` declares a write, including
change notification when observed. For caller-owned state, context overloads
put context before component parameters and `EntityRef`.
`Invoke(ref state)` uses caller-owned state; parameterless `Invoke()` uses the
operation's stored copy. See [Caching operations](Caching-Operations).

## Explicit IDs, lists and parallel work

- For repeated CLR types, pass IDs before the typed callback:
  `world.ForEach(in q, energyId, shieldId, update).Invoke()`.
- For an existing entity span, use the entity-list form instead of scanning the
  world. Inputs are copied when the operation is built.
- Use `ForEachParallel` / `ForEachEntityParallel` for enough independent work to
  offset scheduling cost. Coordinate shared state; there is no shared mutable
  `ref` context form.

## Selection and ordering

Use `Where` for value predicates, then choose a terminal:

```csharp
world.Where(in moving,
        static (in Position position) => position.Value.X > 10)
    .ForEach(static (ref Velocity velocity) => velocity.Value = Vector2.Zero)
    .Invoke();
```

`q.OrderBy(ref comparer).First().Invoke()` performs a linear minimum reduction.
An ordered `ForEach` sorts all selected handles; use it when every match must
be processed in order. Use `ThenBy` for tie-breaks. Filtering before ordering
reduces the sorted set. Comparers implement `IComponentComparer` with typed
`Invoke(in T left, in T right)`; see the grammar for complete forms.

For recurring equality selection, prefer [grouping](Grouping-and-Changes) when
its relocation/memory trade-offs fit. For incremental work, retain
`ForEachChange<T>` rather than scanning and comparing cached component copies.

## An unknown CLR type

A runtime-selected generic functor closes its type from a registration ID:
`world.ForEach(in q, id, typeof(Capture<>)).Invoke()`.
The functor's typed `Invoke` defines the rows; closure/executor preparation is
cached outside the entity loop. Custom interface/base-class constraints are
currently unsupported for this open-generic form, and arbitrary runtime closures
need target-specific AOT verification. Use [visitors](Component-Type-Visitors)
when custom typed dispatch is needed.

[Choosing the API](Choosing-the-API) · [Complete grammar](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md)
