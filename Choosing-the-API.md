# Choosing the DeltaECS API

Choose the unit of work first. Use typed row iteration for many entities,
`EntityData` for a runtime-defined component set on one entity, and a retained
`ForEachChange<T>` for incremental notifications.

## Choose by task

`N` = candidate entities, `C` = chunks, `L` = supplied handles, `K` = data entries,
`P` = predicate matches, `E` = emitted changes. Bounds assume fixed signatures
and exclude user work, cold preparation, mask rebuilding and allocation growth.

| Task | API / example | Cost and reason |
| --- | --- | --- |
| Update known components | **Variadic `ForEach`**: `world.ForEach(in q, update).Invoke()` | `O(C + N)`; direct typed refs, default dense path |
| Same, also need the entity | **Variadic `ForEachEntity`** with `EntityRef` + typed refs | `O(C + N)`; entity view plus direct rows |
| Only identity or genuinely optional/dynamic accesses | **Zero-arity `ForEachEntity`** | `O(C + N)` plus per-entity getter work; equal Big-O does not imply equal speed |
| Enough independent work for multiple workers | `ForEachParallel` / `ForEachEntityParallel` | Linear total work plus scheduling; no guaranteed speedup |
| An existing entity list | Entity-list iteration | `O(L)`; avoids a world scan but resolves handles |
| Added, modified or removed instances | Retained **`ForEachChange<T>`**, optionally `in q` | Initial baseline, then pending membership/dirty chunks/masks/`E`; idle `O(1)` |
| Presence/absence | `WhereAll/Any/None<T...>()` or ID filters | Select before the handler; tags add mask work |
| Repeated equality key | Grouped registration + `WhereAll(value)` | Selects matching archetypes; key writes may relocate rows |
| Ranges or arbitrary values | `Where(in q, predicate)` | `O(C + N + P)`; predicate per candidate |
| One best match | `q.OrderBy(ref comparer).First().Invoke()` | `O(C + N)` minimum reduction; no full sort |
| Every match in order | Ordered `ForEach` | `O(C + N log N)`; buffers and scattered access |
| Order only eligible matches | `Where(...).OrderBy(...)` | `O(C + N + P log P)` for full ordered iteration |
| One known component | `GetReadRef<T>` / `GetRef<T>` | Constant lookup; writable access notifies observers |
| Runtime-defined component set on one entity | **`EntityData`** + `World.Create/Add/Set/AddOrSet` | Warm `O(K + bytes copied)`; retain data to reuse plans |
| Copy one entity to reusable data | `data.Clear(); data.AddOrSet(world, entity)` | Its component rows and active chunk tags, not the whole registry |
| Dynamic typed behavior | `world.Components.Visit(id, visitor)` | Dispatch in preparation or for one-off commands, not per entity |
| Registration categories | `[ComponentGroup(...)]`; `world.GetGroup(...)` | Returns IDs; separate from entity value grouping |
| Completely dynamic tooling | `World.TryRead/TryWrite` | Boxed values; keep out of hot typed loops |

Zero-arity `ForEach` is a generator anchor, not an executable iteration form.
Dynamic IDs with known CLR types still use variadic typed callbacks: pass the IDs
rather than replacing direct parameters with `EntityRef.GetRef<T>()` calls.

## Grouping plus changes

Choose grouping for bounded recurring squad, owner or region keys. Use ordinary
`Where` for range/distance rules and mostly unique frequently changing values.
Grouped chunks grow from 16 to 1024 slots, but keys and archetype combinations
retain metadata and changing keys may move rows.

```csharp
world.Components.Register<MemberOf>(new SchemaId(10), group: true);
Query squad = world.WhereAll(new MemberOf(1)).WhereNone<Paused>();
var changes = world.ForEachChange<Health>(in squad, healthId, onHealthChange);
changes.Invoke(); // Repeat on the same operation
```

The query selects membership; the ID selects **which component's writes** are
observed. Entry reports `Added`, health writes report `Modified`, and exit reports
`Removed` even if health remains on the entity. `Removed` receives a null ref.
The next world data operation resolves grouped writes; do not reuse old refs
across possible relocation. See [Grouping and changes](Grouping-and-Changes)
for a complete runtime-only example and the coalescing contract.

## Keep the hot path direct

- Use `in` / `GetReadRef` for reads and `ref` / `GetRef` for writes. Writable access
  counts as a change even if the value is unchanged; grouped writes also schedule regrouping.
- Retain queries, operations and `EntityData`. `Invoke()` sees live matches;
  recreate a change operation only when its baseline should restart.
- Use `var` locally, `IOperation` for retained traversal fields and
  `IResultOperation<T>` for result terminals. `IOperation<TState>` is mutable context.
- Collect handles before structural changes. Entity-list operations copy inputs
  at construction, so an operation built over an empty list will stay empty.
- Keep `EntityRef` only inside its callback; retain an `Entity` handle instead.
- Use a visitor only when CLR-type dispatch is needed. A fixed typed callback,
  an ID-only structural call or an `EntityData` patch needs no visitor.

[Full selection and complexity tables](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-SELECTION.md) · [Examples](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-EXAMPLES.md) · [Grammar](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md)
