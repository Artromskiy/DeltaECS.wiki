# Grouping and changes

Use value grouping for recurring equality selections such as squad, team, owner
or region. Register with `group: true`; equal whole values share an archetype.
The value remains an ordinary component with one ID/schema. A record struct
provides the required `IEquatable<T>` implementation.

| Need | Choose |
| --- | --- |
| Repeated selection of a bounded squad/owner key | Grouped registration + `WhereAll(value)` |
| Range, distance, or mostly unique frequently changing values | Ordinary registration + `Where` predicate |
| Changes within one selected group | Retained `ForEachChange<T>(in query, id, callback)` |
| Categories of component registrations, e.g. `History` | `[ComponentGroup(...)]` + `world.GetGroup(...)`; returns IDs, not entities |

## Observe a squad's health

This complete example uses only the runtime package:

```csharp
using System;
using Delta.ECS;

using var world = new World();
world.Components.Register<MemberOf>(new SchemaId(10), group: true);
ComponentId healthId = world.Components.Register<Health>(new SchemaId(11));
Entity unit = world.Create(healthId, new Health(100));
world.Add(unit, new MemberOf(1));
Query squad = world.WhereAll(new MemberOf(1));

var changes = world.ForEachChange<Health>(in squad, healthId,
    static (Entity entity, ChangeKind kind, ref Health health) =>
        Console.WriteLine(kind == ChangeKind.Removed
            ? $"{entity.Index}: left the observed set"
            : $"{entity.Index}: {kind}, health={health.Value}"));

changes.Invoke();                             // Added, health=100
world.GetRef<Health>(unit).Value -= 25;
changes.Invoke();                             // Modified, health=75
world.GetRef<MemberOf>(unit) = new MemberOf(2);
changes.Invoke();                             // Removed; Health still exists
world.GetRef<MemberOf>(unit) = new MemberOf(1);
changes.Invoke();                             // Added, health=75
changes.Invoke();                             // No output

public readonly record struct MemberOf(int Squad);
public record struct Health(int Value);
```

The operation watches **Health**, while `MemberOf` selects its observed set.
Moving to another squad reports `Removed` even though Health still exists.
Moving back reports `Added`. Watching `MemberOf` without a query instead reports
its writable access as `Modified`.

You can add `.WhereNone<Paused>()` after registering that tag. Pausing then
reports exit; unpausing reports entry. Filter-only changes do not report
`Modified` if the entity remains in the observed set.

## Select groups

```csharp
Query one = world.WhereAll(new MemberOf(1));
Query either = world.WhereAny(new MemberOf(1)).WhereAny(new MemberOf(2));
Query others = world.WhereNone(new MemberOf(1));
```

`WhereAny` extends one shared OR set. `WhereNone(value)` also allows entities
without the component. Pass `(componentId, value)` for an explicit registration.
`[ComponentSchema(10, group: true)]` enables the same policy through the generated
catalog. Value filters require a grouped registration; its mode cannot be changed later.

## Costs and lifetime

- Group reads skip other archetypes; writes can relocate rows. Writable access
  marks a chunk dirty even if its value stays equal.
- The **next world data operation**, including `Invoke()`, resolves pending
  regrouping. Active iteration defers movement; nested work uses its existing placement.
- Do not reuse a borrowed ref after another operation can relocate its row.
- Small chunks grow from 16 to 1024 slots; they do not automatically shrink.
  Distinct keys/combinations retain metadata, so unbounded keys still waste memory.

## Change contract

Keep each operation across calls. First invocation reports current matches as
`Added`; subsequent calls consume coalesced additions, writes and removals.
Writable access counts as a change even if the value is unchanged. Components
and tags use the same rule. `Removed` has a null component ref and the original,
possibly stale entity: never read that ref.

Add then remove can cancel; remove then add for an already observed instance
becomes `Modified`. Entity generations keep old removal and new addition separate
when an index is reused. Intermediate filter exits/reentries coalesce between
invocations. The callback's own writes do not notify that same operation again.
`Where` predicate views are not accepted by `ForEachChange`.

[Choosing the API](Choosing-the-API) · [Complete signatures](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md)
