# DeltaECS Wiki

This wiki is the user guide for DeltaECS: an archetype ECS for .NET with typed source-generated queries, iteration and structural operations.

## Documentation

- [Quick start](Quick-start) — install the runtime and generator, register components and run a system.
- [API grammar](API-grammar) — canonical argument order and generated API families.
- [Queries and tags](Queries-and-tags) — compose `All`, `Any` and `None` filters, including data-less tags.
- [Iteration](Iteration) — read/write access, entity lists, callback context and functors.
- [Structural operations](Structural-operations) — create, add, set, remove and destroy.
- [Parallel execution](Parallel-execution) — use the parallel callback family and select worker count.
- [Stamps and change tracking](Stamps-and-change-tracking) — read-only revision tokens and stamp iteration.
- [Source generation](Source-generation) — generated API shapes and optional static-lambda interception.

## Repository references

- [API grammar in the repository](https://github.com/Artromskiy/DeltaECS/blob/main/docs/API-GRAMMAR.md)
- [API examples](https://github.com/Artromskiy/DeltaECS/blob/main/docs/usage-examples.md)
- [Benchmark results](https://github.com/Artromskiy/DeltaECS/blob/main/docs/benchmarks/ecs-csharp-results.md)
- [NuGet packages](https://www.nuget.org/packages/DeltaECS)

Examples use DeltaECS 0.0.32 and the API in the repository's current `main` branch.