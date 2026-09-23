# Parallel execution

Use `ForEachParallel` or `ForEachEntityParallel` when the callback can process different entities independently.

```csharp
world.ForEachParallel<Position, Velocity>(in moving,
    static (ref Position position, in Velocity velocity) =>
        position.X += velocity.X,
    workerCount: 4);
```

The entity-aware form also supplies `Entity`:

```csharp
world.ForEachEntityParallel(in moving,
    static (Entity entity, ref Position position) =>
        position.X += entity.Index,
    workerCount: 4);
```

The same API grammar supports entity lists, explicit IDs, functors and callback context.

## Worker count

Pass `workerCount` to state how many workers to request. Zero selects the runtime default; requests are clamped to the supported range and available work. The parallel API always selects the parallel execution family explicitly; use ordinary `ForEach` when you want the ordinary sequential API.

## Context and data ownership

Parallel context can be read-only or copied by value. Mutable shared `ref` callback context is not available, because multiple workers would otherwise mutate the same state without a defined synchronization policy.

A `ref` component parameter still writes its entity's component. Keep each worker's writes independent. Avoid writing to shared counters, collections, or referenced objects unless the callback applies its own synchronization or partitions that data safely.

## Choose parallel work deliberately

Parallel execution has scheduling overhead. Select it when the workload is large enough to benefit and the callback can safely run concurrently. Worker count is a caller choice and can be tuned for the application's workload. For simple or small work, ordinary `ForEach` may be the better fit.

## Stamp parallel forms

Stamp traversal also has parallel variants:

```csharp
world.ForEachStampParallel<Health>(in query,
    static (in Stamp stamp) => Observe(stamp),
    workerCount: 4);
```

The callback is read-only. Use `ForEachEntityStampParallel` to include the current entity.
