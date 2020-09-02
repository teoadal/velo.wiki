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

## Create ~Brave~ new world

```cs
var entityState = dependencyProvider.GetRequired<IEntityState>();
var systemService = dependencyProvider.GetRequired<ISystemServices>(); 

await entityState.NewAsync(systems); // clear state, run cleanup, bootstrap and init systems
```

## Create an actor

```cs
var entityState = dependencyProvider.GetRequired<IEntityState>();

var actor = entityState.CreateActor();              // default Actor
var myActor = entityState.CreateActor<MyActor>();   // MyActor inherited from Actor
```

Register your [IActorBuilder](https://github.com/teoadal/velo/blob/master/src/Velo.ECS/Actors/Factory/IActorBuilder.cs) to create [Actors](https://github.com/teoadal/velo/blob/master/src/Velo.ECS/Actors/Actor.cs).

```cs
var dependencyCollection = new DependencyCollection()
    .AddSingleton<IActorBuilder, MyActorBuilder>()
```

## Actor components

```cs
var componentFactory = dependencyProvider.GetRequired<IComponentFactory>();

var actor = entityState.Actors.Get(123); // get an actor by id
actor.AddComponent(componentFactory.Create<HealthComponent>());
actor.RemoveComponent<BlessController>();
```

## Filter actors by components

```cs
var actorContext = dependencyProvider.GetRequired<IEntityState>().Actors;
var filter = actorContext.GetFilter<HealthComponent, MoveComponent>(); // contains Health and Move components
var filteredSubjects = filter.Select(actor => actor.Component1.Subject);
```

Add filters with [dependency injection](https://github.com/teoadal/velo/wiki/Dependency-injection) to your instances

```cs
public class MySystem : IBeforeUpdateSystem {

    private readonly IActorFilter<MoveComponent> _units;

    public MySystem(IActorFilter<MoveComponent> units) {
        _units = units;
    }
    
    public Task BeforeUpdate(CancellationToken cancellationToken) {
        foreach (var actorWrapper in _units.Where(unit => unit.Component1.Walk)) {
              actorWrapper.Component1.Position.X += 1;
        }
    }
}
```

### Actor groups by actor type

```cs
var actorContext = dependencyProvider.GetRequired<IEntityState>().Actors;
var actorGroup = actorContext.GetGroup<MyActor>(); // contains only MyActor instances

actorGroup.Foreach(actor => actor.Health++);
```


## Update state (run systems)

```cs
var systemService = dependencyProvider.GetRequired<ISystemService>();

await systemService.Update(cancellationToken);
```

## Load assets

Load assets from json files. Asset is immutable entity (template, type). Example of assets file:

```jsonc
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

## Load state

```cs
var systemService = dependencyProvider.GetRequired<ISystemServices>(); // run bootstrap and init systems
var entityState = dependencyProvider.GetRequired<IEntityState>();

await entityState.LoadAsync(systems, "saves/entity_state.json");
```

## Save state

```cs
var systemService = dependencyProvider.GetRequired<ISystemServices>(); // run bootstrap and init systems
var entityState = dependencyProvider.GetRequired<IEntityState>();

entityState.Save("saves/entity_state.json"); // lock IActorContext and save actors
```