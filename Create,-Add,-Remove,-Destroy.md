# Structural changes and EntityData

Use a direct typed call for known components, IDs for membership-only changes,
and `EntityData` for a runtime-defined set of values on one entity. Position,
Velocity and Paused below come from [Quick start](Quick-start).

```csharp
Entity unit = world.Create<Position>();
world.Add(unit, new Velocity(new Vector2(2, 1)));
world.Set(unit, new Position(new Vector2(4, 8)));
world.AddOrSet(unit, new Position(new Vector2(6, 8)));
world.Remove<Velocity>(unit);
```

| Intent | API | Behavior |
| --- | --- | --- |
| Create with defaults or typed values | `Create` | Returns an entity; batch forms can fill caller output |
| Add missing components | `Add` | Existing values remain unchanged |
| Update existing values | `Set` | Requires the selected components to be present |
| Ensure components and update values | `AddOrSet` | Adds missing components and writes supplied values |
| Remove membership | `Remove` | Entity remains alive |
| End entity lifetime | `Destroy` | Invalidates the entity handle |

For several known components, one variadic structural call applies a combined
transition. Membership-only ID calls need no generic types. List/query forms
return counts of affected entities:

```csharp
Query paused = world.WhereAll<Paused>();
int unpaused = world.Remove<Paused>(in paused);
int destroyed = world.Destroy(entities); // Supplied entity span/array
```

Immediate structural changes are forbidden inside an active traversal. Collect
handles and apply a batch afterwards, or use a predicate terminal such as
`world.Where(in q, predicate).Remove<Paused>().Invoke()`.

## EntityData

```csharp
ComponentId positionId = world.Components.GetPrimary<Position>();
ComponentId pausedId = world.Components.GetPrimary<Paused>();
var data = new EntityData();
data.Add(positionId, new Position(new Vector2(4, 8)));
data.Add(pausedId); // The world resolves membership without a typed payload
Entity unit = world.Create(data);

data.Set(positionId, new Position(new Vector2(12, 8)));
int applied = world.Set(unit, data); // 2: the entire set is present
world.AddOrSet(unit, data);

data.Clear();
data.AddOrSet(world, unit);          // Capture one entity, including its tags
foreach (ComponentId id in data.ComponentIds)
{
    Console.WriteLine(id.Value);
}
```

`World.Add(entity, data)` returns the number of entries added.
`World.Set(entity, data)` returns `data.Count`, or zero without applying values
if any entry is missing. `World.AddOrSet` returns `void`. Presence-only entries
preserve existing values; new data components receive defaults.

Retain a data instance to reuse world-owned plans. Value changes keep preparation
reusable; changes to its ID set invalidate it. Captures are shallow. The ID span
borrows storage until the container changes. For full-world snapshots, prefer
typed row traversals rather than capturing entities individually.

[Choosing the API](Choosing-the-API) · [Grammar](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md#entity-data)
