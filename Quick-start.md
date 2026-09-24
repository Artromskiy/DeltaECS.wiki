# Quick start

Run one generated system in a .NET 10 console app.

## 1. Create a project and install DeltaECS

```sh
dotnet new console --framework net10.0 -n HelloDeltaECS
cd HelloDeltaECS
dotnet add package DeltaECS --version 0.0.32
dotnet add package DeltaECS.Generators --version 0.0.32
```

The runtime stores entities and components. The generator adds the typed query and `ForEach` APIs to your project at build time.

## 2. Replace `Program.cs`

```csharp
using System;
using Delta.ECS;

var layouts = new ComponentLayoutRegistry();
layouts.Register<Counter>(new SchemaId(1));
using var world = new World(layouts);

Entity counter = world.Create<Counter>();
Query counters = world.WhereAll<Counter>();

world.ForEach(in counters,
    static (ref Counter value) => value.Count++);

Console.WriteLine(world.Get<Counter>(counter).Count); // 1

public struct Counter
{
    public int Count;
}
```

`Register` makes the component available to this world. `Create<Counter>()` adds it with its default value. `WhereAll<Counter>()` selects entities that have it, and `ref Counter` lets the callback update the stored value.

Use a unique, stable `SchemaId` for each registered component layout in your application.

## Where to go next

- [Queries and tags](Queries-and-tags)
- [Iteration, context and functors](Iteration)
- [Structural operations](Structural-operations)
- [Complete API grammar](API-grammar)
