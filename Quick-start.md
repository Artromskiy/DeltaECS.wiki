# Quick start

Install the runtime and generator in the consuming project:

```sh
dotnet add package DeltaECS
dotnet add package DeltaECS.Generators
```

Put this in `Program.cs`. It creates an entity, moves it once and prints `2`:

```csharp
using System;
using System.Numerics;
using Delta.ECS;

using var world = new World();
world.Components.Register<Position>(new SchemaId(1));
world.Components.Register<Velocity>(new SchemaId(2));
world.Components.Register<Paused>(new SchemaId(3));
Entity player = world.Create<Position>();
world.GetRef<Position>(player) = new Position(Vector2.Zero);
world.Add(player, new Velocity(new Vector2(2, 1)));
Query moving = world.WhereAll<Position, Velocity>().WhereNone<Paused>();

var move = world.ForEach(in moving,
    static (ref Position position, in Velocity velocity) =>
        position.Value += velocity.Value);
move.Invoke();
Console.WriteLine(world.Get<Position>(player).Value.X); // 2

public record struct Position(Vector2 Value);
public record struct Velocity(Vector2 Value);
public record struct Paused;
```

Components are ordinary C# types. Empty structs become tags. `in` reads a row;
`ref` writes it. The query describes live matches. `ForEach` builds an operation;
`Invoke()` runs it, and retaining the operation reuses its preparation.

The runtime provides storage, visitors, grouping and change tracking. The
source generator supplies typed variadic iteration and other shapes used by
consumer code. These examples use modern C# record structs; ordinary structs
work too.

[Choosing the API](Choosing-the-API) · [Queries](Components,-Tags-and-Queries) · [Iteration](Entity-Component-Iteration)
