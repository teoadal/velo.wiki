## Register many services from one library

```cs
var dependencyProvider = new DependencyCollection()
     .AddLogger()        // log service
     .AddSettings()      // configuration from files and command line
     .AddMapper()        // simple mapper for map property to property
     .AddEmitter()       // mediator or CQRS pattern implementation
     .AddJson()          // simple json de/serializer
     .BuildProvider()    // dependency injection
```

## Use popular services

### Dependency injection

```cs
var dependencies = new DependencyCollection()
     .AddSingleton<IFooRepository, FooRepository>()
     .AddScoped<BooService>();
```

Read more about [dependency injection here](https://github.com/teoadal/velo/wiki/Dependency-injection).

### Structured Logging

```cs
var logger = _dependencyProvider.GetService<ILogger<MyClass>>(); // logger for a sender
logger.Warning("My warning message with {arg1}, {arg2} and structure logging", arg1, arg2);
```

Read more about [logging here](https://github.com/teoadal/velo/wiki/Logger).

### Resolve some settings as an object

```cs
var mySettings = dependencyProvider.Get<MySettings>(); // from your own file
```

Read more about [settings here](https://github.com/teoadal/velo/wiki/Configuration).

### Simple mapping

```cs
var mapper = dependencyProvider.Get<IMapper<Boo>>(); // as singleton in the runtime
var boo = mapper.Map(foo);
```

### Mediator (or CQRS)

```cs
var mediator = dependencyProvider.Get<IEmitter>();
var answer = await mediator.Ask<Foo>(query);  // ask question and receive answer
await mediator.Execute(command);              // execute command 
await mediator.Publish(notification);         // publish notification
```

Read more about [CQRS here](https://github.com/teoadal/velo/wiki/Mediator-(CQRS)).

### Json serializer and deserializer

```cs
var jsonConverter = dependencyProvider.Get<JConverter>();
var deserialized = jsonConverter.Deserialize<Foo>("{ ... }");     // deserialization
var serialized = jsonConverter.Serialize(deserialized);           // serialization
```