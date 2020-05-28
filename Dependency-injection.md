## Create dependency collection

```cs
var dependencies = new DependencyCollection();
```

## Add dependency

```cs
var dependencies = new DependencyCollection()
     .AddInstance(instance) // singleton
     .AddSingleton<IFooRepository, FooRepository>()
     .AddScoped<ISession, Session>()
     .AddTransient<Boo>()
```

## Build dependency provider

```cs
var dependencyProvider = new DependencyCollection()
     ...
     .BuildProvider();
```

## Resolve dependency

```cs
var repository = _dependencyProvider.Get<IRepository>();     // can be null
var something = _dependencyProvier.GetRequired<ISomething>() // can't be null
```

## Configure dependency

```cs
var contracts = new [] { typeof(IRepository), typeof(IFooRepository) };
var implementation = typeof(FooRepository);

var dependencies = new DependencyCollection()
     .AddDependency(contracts, implementation, DependencyLifetime.Scoped);
```

You can register your implementation of [IDependency](https://github.com/teoadal/velo/blob/master/src/Velo/DependencyInjection/Dependencies/Dependency.cs).
