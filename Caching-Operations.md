# Caching operations

Build an operation once and invoke it against current matches:

```csharp
public sealed class MovementSystem
{
    private readonly IOperation _move;

    public MovementSystem(World world)
    {
        Query moving = world.WhereAll<Position, Velocity>().WhereNone<Paused>();
        _move = world.ForEach(in moving,
            static (ref Position position, in Velocity velocity) =>
                position.Value += velocity.Value);
    }

    public void Update() => _move.Invoke();
}
```

This fragment uses `Delta.ECS` and the [Quick start](Quick-start) component
types. The query is live: new matching entities, chunks and groups are included.
The operation reuses prepared accesses; it is not a snapshot of entity handles.

| Storage | Use |
| --- | --- |
| `var operation` | Local concrete generated operation, no interface boxing |
| `IOperation` | Retained traversal field; a generated struct boxes once on assignment |
| `IResultOperation<T>` / `EcsResultOperation<T>` | Result terminal |
| `IOperation<TState>` | Caller-owned mutable state, not a result |

Functor/context operations keep a copy. Parameterless `Invoke()` uses that
copy; `Invoke(ref state)` uses caller-owned state. Refresh per-call counters,
budgets and moving origins before invocation. Changing a struct copied into an
operation does not change the stored copy.

Construction can allocate for closures, copied input lists, ordering and change
subscriptions. Entity-list and ID-span inputs are copied during construction;
a list filled later will not update the saved input. Changing the desired query
or group value requires building a new operation.

Retain `EntityData` too: its world-owned plans survive value changes but are
invalidated by changes to its ID set. Retain each `ForEachChange<T>` to preserve
its baseline; rebuilding restarts initial `Added` reporting.

Use read-only access for reads. Writable accesses notify observers and grouped
writes schedule regrouping for the next world data operation. Never retain an
`EntityRef` past its callback or a component ref past possible relocation.

[Choosing the API](Choosing-the-API) · [Grouping and changes](Grouping-and-Changes)
