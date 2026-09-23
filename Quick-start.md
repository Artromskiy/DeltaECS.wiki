# Quick start

This guide uses DeltaECS `0.0.32`. Keep the runtime and generator package versions aligned.

## 1. Add the packages

```xml
<ItemGroup>
  <PackageReference Include="DeltaECS" Version="0.0.32" />
  <PackageReference Include="DeltaECS.Generators" Version="0.0.32" PrivateAssets="all" />
</ItemGroup>
```

`DeltaECS.Generators` is a build-time analyzer. It emits extension methods into the application that calls the API and is not needed at runtime. `DeltaECS.Systems` is optional; use it when you want the scheduler package.

## 2. Define components

Components are ordinary C# value or reference types. The common hot-path representation is a small struct.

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

## 3. Register layouts and create a world

Every component layout used by a world must be registered before creating entities that contain it. A `SchemaId` is the stable schema identity; the returned `ComponentId` identifies this registration in the world.

```csharp
var layouts = new ComponentLayoutRegistry();
ComponentId positionId = layouts.Register<Position>(new SchemaId(1));
ComponentId velocityId = layouts.Register<Velocity>(new SchemaId(2));
using var world = new World(layouts);
```

## 4. Create and update an entity

```csharp
Entity entity = world.Create(positionId, new Position { X = 10 });
world.Add(entity, velocityId, new Velocity { X = 2 });
```

The generic convenience API uses the primary registration for each CLR type. Pass a `ComponentId` when you need a specific registration.

## 5. Query and iterate

```csharp
Query moving = world.WhereAll<Position, Velocity>();
world.ForEach(in moving,
    static (ref Position position, in Velocity velocity) =>
        position.X += velocity.X);

Console.WriteLine(world.Get<Position>(entity).X); // 12
```

`ref` means the callback can write the stored component. `in` is read-only. The callback is static, so it does not capture surrounding locals. See [Iteration](Iteration) for context, functor and entity-list forms.

## Whole example

```csharp
using System;
using Delta.ECS;

var layouts = new ComponentLayoutRegistry();
ComponentId positionId = layouts.Register<Position>(new SchemaId(1));
ComponentId velocityId = layouts.Register<Velocity>(new SchemaId(2));
using var world = new World(layouts);

Entity entity = world.Create(positionId, new Position { X = 10 });
world.Add(entity, velocityId, new Velocity { X = 2 });
Query moving = world.WhereAll<Position, Velocity>();
world.ForEach(in moving,
    static (ref Position position, in Velocity velocity) =>
        position.X += velocity.X);
Console.WriteLine(world.Get<Position>(entity).X); // 12

public struct Position { public float X; }
public struct Velocity { public float X; }
```

## Next steps

- [API grammar](API-grammar) for the complete overload families.
- [Queries and tags](Queries-and-tags) for composition filters and tags.
- [Structural operations](Structural-operations) for batch changes and creation.
- [Source generation](Source-generation) for generator setup and interception.
