# Components, tags and queries

Register a CLR type with a stable `SchemaId`; retain its `ComponentId` when
configuration selects registrations or several registrations share one type.
The examples extend [Quick start](Quick-start).

```csharp
ComponentId energyId = world.Components.Register<float>(new SchemaId(20));
ComponentId shieldId = world.Components.Register<float>(new SchemaId(21));
Query resources = world.WhereAll(energyId, shieldId).WhereNone<Paused>();
```

Typed calls select the primary registration. Explicit IDs select the intended
registration while keeping ordinary typed access, e.g.
`world.GetReadRef<float>(entity, shieldId)`. Use
`world.Components.TryGetComponentId(schemaId, out var id)` to resolve a stable
schema; `GetComponentIds<T>()` lists all registrations of a CLR type.

## Select entities

| Filter | Meaning | Example |
| --- | --- | --- |
| `WhereAll` | Every listed component/tag is present | `world.WhereAll<Position, Velocity>()` |
| `WhereAny` | At least one shared alternative is present | `world.WhereAny(energyId, shieldId)` |
| `WhereNone` | No listed component/tag is present | `query.WhereNone<Paused>()` |
| Value overload | Exact grouped values | `world.WhereAll(new MemberOf(1))` |
| `Where` predicate | Arbitrary values, checked per candidate | `world.Where(in q, static (in Position p) => p.Value.X > 0)` |

Chain filters on the returned `Query`. Repeated `WhereAny` calls extend one OR
set, rather than creating separate groups of alternatives. Queries see current
matches and can be retained. For runtime-built ID sets, use `ReadOnlySpan<ComponentId>`
or `QuerySpec` plus `world.CreateQuery(in spec)`.

An empty non-primitive struct is a tag: it stores membership without a payload.
The same add/remove/getter/iteration APIs apply; typed tag reads return a default
value or dummy ref. A writable tag ref participates in change tracking.

## Distinguish the two meanings of group

**Entity value grouping** uses `Register<T>(schema, group: true)`: equal component
values share archetypes and `WhereAll/Any/None(value)` selects them. Choose it for
recurring squad/owner keys. See [Grouping and changes](Grouping-and-Changes).

**Registration groups** label component IDs, for example those included in history:

```csharp
[ComponentSchema(30)]
[ComponentGroup(Groups.History)]
public record struct Health(int Value);

public enum Groups { History, Temp }
```

After registering the generated catalog, `world.GetGroup(Groups.History)` returns
its IDs. These groups do not select entities or alter storage. For flags,
`GetGroup` looks up the exact value; a combined flags argument does not union
individual groups. See the [group grammar](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md).

[Choosing the API](Choosing-the-API) · [Structural changes and EntityData](Create,-Add,-Remove,-Destroy)
