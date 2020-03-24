# Dependency injection

## Create dependency collection

```cs
var dependencies = new DependencyCollection();
```

## Add dependency with lifetimes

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
var repository = _dependencyProvider.GetService<IRepository>();     // can be null
var something = _dependencyProvier.GetRequiredService<ISomething>() // can't be null
```