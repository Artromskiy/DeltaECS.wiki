# Iteration

Generated `ForEach` callbacks expose component access through the callback parameter modifiers. Use `ForEach` for component rows and `ForEachEntity` when the current handle is also needed.

## Read and write rows

```csharp
world.ForEach(in moving,
    static (ref Position position, in Velocity velocity) =>
        position.X += velocity.X);
```

- `ref T` provides writable access to the stored component.
- `in T` or `ref readonly T` provides read-only access without a value copy.
- A value parameter receives a copy.

The callback component order follows the type/ID selector order. Request only rows present on every entity selected by the query.

## Include the entity handle

```csharp
world.ForEachEntity(in moving,
    static (Entity entity, ref Position position, in Velocity velocity) =>
    {
        position.X += velocity.X;
        ReportMovement(entity);
    });
```

Entity-only traversal is supported:

```csharp
world.ForEachEntity(in query,
    static (Entity entity) => Log(entity));
```

## Iterate a supplied list

An entity-list form limits traversal to the supplied candidates; an optional query adds another filter:

```csharp
world.ForEach<Position>(candidates,
    static (ref Position position) => position.X = 0);

world.ForEachEntity<Position>(candidates, in visible,
    static (Entity entity, in Position position) => Draw(entity, position));
```

Use world-wide query iteration when the system owns the whole matching set. Use the list form when another part of the application supplies the candidates.

## Pass callback context

Context is passed by the caller before the callback and avoids capturing local state:

```csharp
var state = (Step: 0.016f, Updated: 0);
world.ForEach(in moving, ref state,
    static (ref (float Step, int Updated) state,
        ref Position position, in Velocity velocity) =>
    {
        position.X += velocity.X * state.Step;
        state.Updated++;
    });
```

Context is passed by `ref`, `in`/`ref readonly`, or by value according to the API form. In parallel APIs, context is read-only or by value; mutable shared `ref` context is not supported.

Tuple element names improve readability but do not affect the CLR type. If separate callbacks need distinct context types, use named structs rather than tuples with different element names but identical element types.

## Reuse a struct functor

```csharp
public struct Move : IForEach
{
    public float Step;

    public void Invoke(ref Position position, in Velocity velocity)
        => position.X += velocity.X * Step;
}

var move = new Move { Step = 0.016f };
world.ForEach(in moving, ref move);
```

The generator reads the functor's `Invoke` signature to determine component types and access modes, then emits a typed overload. The `IForEachEntity` family includes entity identity; context functor contracts are available for separate caller-owned context.

## Use `ComponentId` registrations

The callback stays strongly typed while IDs select concrete registrations:

```csharp
world.ForEach<Position, Velocity>(in moving,
    positionId, velocityId,
    static (ref Position position, in Velocity velocity) =>
        position.X += velocity.X);
```

A non-generic form can infer callback row types:

```csharp
world.ForEach(in moving, positionId, velocityId,
    static (ref Position position, in Velocity velocity) =>
        position.X += velocity.X);
```

## Static lambdas and interception

Static lambdas avoid captures. When optional compiler interception is configured and the callback shape is supported, the call can be lowered to generated functor execution without changing its source syntax. Ordinary generated callback calls work without interception. See [Source generation](Source-generation).
