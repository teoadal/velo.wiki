[![NuGet](https://img.shields.io/nuget/v/velo.ecs.svg)](https://www.nuget.org/packages/velo.ecs) 
[![NuGet](https://img.shields.io/nuget/dt/velo.ecs.svg)](https://www.nuget.org/packages/velo.ecs)

[Entity-component-system](https://en.wikipedia.org/wiki/Entity_component_system) (ECS) is an architectural pattern that is mostly **used in game development**.

## Install

Install Velo.ECS with the following command [from NuGet](https://www.nuget.org/packages/velo.ecs):

```ini
Install-Package Velo.ECS
```

## Bootstrap

```cs
var dependencyProvider = new DependencyCollection()
    .AddECS()                       // ECS infrastructure
    .AddAssets("assets.json")       // source of immutable data from json-file to entity context
    .AddSystem<FirstSystem>()       // your ECS system
    .Scan(scanner => scanner.       
         .AssemblyOf<SecondSystem>() // scan assembly...
         .RegisterSystems()).        // ...and register all implementations of ECS systems
   .BuildProvider();
```

## Load assets

Load assets from json files. Asset is immutable entity (template, type).

```json
[
    {
        "id": "warrior",      // asset id - number or string 
        "name": "Warrior",    // display name
        "_type": "unitAsset", // asset class name
        "components": {
            "stats": {
                  "health": 100,
                  "attack": 5,
                  "defence": 10
            } 
        }
    },
    {
        "id": 271,
        "name": "Student",
        "updateTo": "warrior" // reference to other asset by number of string id
        "_type": "unitAsset",
        "components": {
            "stats": {
                  "health": 5,
                  "attack": 2,
                  "defence": 1
            }
        }
    }
]
```


## Create actor

```cs
var entityState = dependencyProvider.GetRequired<IEntityState>();
var actor = entityState.CreateActor();              // default Actor
var myActor = entityState.CreateActor<MyActor>();   // MyActor inherited from Actor
```

Register your [IActorBuilder](https://github.com/teoadal/velo/blob/master/src/Velo.ECS/Actors/Factory/IActorBuilder.cs) for create Actors.

```cs
var dependencyCollection = new DependencyCollection()
    .AddSingleton<IActorBuilder, MyActorBuilder>()
```