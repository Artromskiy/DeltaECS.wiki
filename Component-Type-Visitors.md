# Component visitors

A visitor turns a runtime `ComponentId` into a generic `Visit<T>(id)` call.
Use it when the CLR type is unknown and your code needs typed behavior.
If you only need membership, pass IDs directly; if you need a set of values
for one entity, use [EntityData](Create,-Add,-Remove,-Destroy#entitydata).

## Apply a command to an unknown component type

No handler registry is necessary for a one-off command:

```csharp
using System;
using Delta.ECS;

using var world = new World();
world.Components.BindInterface<Health, IDamageable>();
world.Components.BindInterface<Durability, IDamageable>();
ComponentId healthId = world.Components.Register<Health>(new SchemaId(1));
world.Components.Register<Durability>(new SchemaId(2));
Entity target = world.Create(healthId, new Health(100));

world.Components.Visit(healthId, new DamageVisitor(world, target, 25));
Console.WriteLine(world.Get<Health>(target).Value); // 75

public interface IDamageable { void ApplyDamage(int amount); }
public record struct Health(int Value) : IDamageable
{
    public void ApplyDamage(int amount) => Value -= amount;
}
public record struct Durability(int Value) : IDamageable
{
    public void ApplyDamage(int amount) => Value -= amount;
}
public sealed class DamageVisitor(World world, Entity target, int amount)
    : IComponentVisitor<IDamageable>
{
    public void Visit<T>(ComponentId id) where T : IDamageable
    {
        if (world.Has(target, id))
        {
            world.GetRef<T>(target, id).ApplyDamage(amount);
        }
    }
}
```

The constrained call mutates the stored struct. Casting its value to
`IDamageable` would box a copy. `ConstraintType` is supplied automatically.

## Choose a visitor contract

| Contract | Use when |
| --- | --- |
| `IUnconstrainedComponentVisitor` | Accept any CLR type; no interface binding needed |
| `IComponentVisitor<TInterface>` | Call interface behavior; bind each CLR type with `BindInterface` |
| `IStructComponentVisitor`, `IUnmanagedComponentVisitor`, `IClassComponentVisitor` | Require that CLR shape |
| `INewComponentVisitor`, `IClassNewComponentVisitor` | Require `new()` or `class, new()` |
| Shape contract with `<TInterface>` | Require both shape and interface |

`IComponentVisitor` is only the common marker. `TryVisit(id, visitor)` returns
whether dispatch occurred; `Visit` silently skips an unknown ID, null visitor
or unsupported route. Every registration supports an unconstrained visitor.
Narrower routes depend on constraints visible at registration, so generic
registration helpers must declare the constraints they require.

One `BindInterface<T, TInterface>()` covers every schema registration of `T`.
These are runtime APIs and need no generator. For virtual shape hooks, derive
from `GeneralComponentTypeVisitor<TInterface>`; see the
[grammar](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md#component-registration-and-type-visitors).

For repeated commands, dispatch once and retain typed handlers. For dense world
work, prepare typed operations per registration instead of visiting every entity.
Runtime-selected open generic functors currently do not accept user-defined
interface/base-class constraints; use a closed constrained handler in that case.

[Choosing the API](Choosing-the-API) · [Iteration](Entity-Component-Iteration)
