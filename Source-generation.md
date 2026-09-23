# Source generation

The generator package adds typed overloads in the consumer project. It examines API calls and functor signatures and emits the matching query factories, callback overloads, structural forms and predicate terminals.

## Package setup

Reference `DeltaECS.Generators` from the project that contains system calls, next to the runtime package:

```xml
<ItemGroup>
  <PackageReference Include="DeltaECS" Version="0.0.32" />
  <PackageReference Include="DeltaECS.Generators" Version="0.0.32" PrivateAssets="all" />
</ItemGroup>
```

`PrivateAssets="all"` keeps the generator as a build dependency of the consuming project rather than a runtime dependency of its users. No ECS-specific attributes are needed on component types.

## What the generator supplies

Depending on the source API calls, generated forms include:

- typed `WhereAll`, `WhereAny` and `WhereNone` factories and `Query` chaining;
- component-bearing `ForEach` and `ForEachEntity` callbacks;
- parallel and stamp iteration families;
- callback forms selected by positional `ComponentId` values;
- overloads inferred from struct functor `Invoke` methods;
- generated multi-component `Add`, `Remove`, `Set` and `Create` forms;
- query-wide `Where` and `WhereEntity` views and their terminals.

The grammar of these forms is summarized in [API grammar](API-grammar).

## Ordinary generated callbacks

Static lambdas and delegate callbacks work with the ordinary generated API. Interception is optional. Capturing callbacks retain ordinary delegate behavior.

```csharp
world.ForEach(in query,
    static (ref Position position, in Velocity velocity) =>
        position.X += velocity.X);
```

## Optional static-lambda interception

On compiler versions that support C# interceptors, eligible synchronous static non-capturing calls can be redirected to generated execution. Enable the generated namespace for the consumer compiler:

```xml
<PropertyGroup>
  <InterceptorsNamespaces>$(InterceptorsNamespaces);Delta.ECS.Generated</InterceptorsNamespaces>
</PropertyGroup>

<ItemGroup>
  <CompilerVisibleProperty Include="InterceptorsNamespaces" />
</ItemGroup>
```

The source call remains the same. Interception is a compiler optimization path, not a requirement for API correctness. Unsupported call shapes keep ordinary generated delegate behavior; consult the generator package guide and analyzer diagnostics for details.

## Inspect generated source

For investigation, ask the compiler to write generated files under the intermediate output directory:

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)generated</CompilerGeneratedFilesOutputPath>
</PropertyGroup>
```

Generated files are build outputs. Do not copy them into application source.

## References

- [Generator package guide](https://github.com/Artromskiy/DeltaECS/blob/main/docs/packages/DeltaECS.Generators.README.md)
- [Generator reference](https://github.com/Artromskiy/DeltaECS/blob/main/docs/src/DeltaECS.Generators/README.md)
- [Runnable sample](https://github.com/Artromskiy/DeltaECS/tree/main/samples/DeltaECS.AotSample)
