[![NuGet](https://img.shields.io/nuget/v/velo.extensions.dependencyinjection.svg)](https://www.nuget.org/packages/velo.extensions.dependencyinjection) 
[![NuGet](https://img.shields.io/nuget/dt/velo.extensions.dependencyinjection.svg)](https://www.nuget.org/packages/velo.extensions.dependencyinjection)

[Entity-component-system](https://en.wikipedia.org/wiki/Entity_component_system) (ECS) is an architectural pattern that is mostly **used in game development**.

## Install

```ini
Install-Package Velo.ECS
```

## Bootstrap

```cs
var dependencyProvider = new DependencyCollection()
    .AddECS()                       // ECS infrastructure
    .AddAssets("assets.json")       // source of immutable data from json-file to entity context
    .AddSystem<FirstSystem>()       // your ECS system
    .Scan(scanner => scanner.       // scan assemblies and register all ECS system implementations
         .AssemblyOf<SecondSystem>
         .RegisterSystems())
   .BuildProvider();
```