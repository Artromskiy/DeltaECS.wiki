# Quick start

## 1. Add the NuGet packages

Add [DeltaECS](https://www.nuget.org/packages/DeltaECS/) and [DeltaECS.Generators](https://www.nuget.org/packages/DeltaECS.Generators/) to your project:

```xml
<ItemGroup>
  <PackageReference Include="DeltaECS" Version="0.0.32" />
  <PackageReference Include="DeltaECS.Generators" Version="0.0.32" />
</ItemGroup>
```

## 2. Define your components

Put these types in `Components.cs`:

```csharp
public struct Position
{
    public float X;
    public float Y;
}

public struct Velocity
{
    public float X;
    public float Y;
}
```

## 3. Create a world and register the components

Start `Program.cs` with:

```csharp
using System;
using Delta.ECS;

using var world = new World();

ComponentId positionId = world.Layouts.Register<Position>(new SchemaId(1));
_ = world.Layouts.Register<Velocity>(new SchemaId(2));
```

## 4. Create an entity and add its components

Continue in `Program.cs`:

```csharp
Entity entity = world.Create(positionId);
world.Set(entity, new Position { X = 1f, Y = 2f });
world.Add(entity, new Velocity { X = 0.5f, Y = -1f });
```

## 5. Create a query and process its entities

Continue in `Program.cs`:

```csharp
Query query = world.WhereAll<Position, Velocity>();

world.ForEach(
    in query,
    static (ref Position position, in Velocity velocity) =>
    {
        position.X += velocity.X;
        position.Y += velocity.Y;
    });

Position result = world.Get<Position>(entity);
Console.WriteLine($"{result.X}, {result.Y}");
```
