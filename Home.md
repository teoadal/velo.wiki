## Register many services from one library

```cs
var dependencyProvider = new DependencyCollection()
     .AddLogger()        // log service
     .AddSettings()      // configuration from files and command line
     .AddMapper()        // simple mapper from map property to property
     .AddEmitter()       // mediator or CQRS-pattern implementation
     .AddJsonConverter() // simple json de/serializer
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

### Structure logging

```cs
var logger = _dependencyProvider.GetService<ILogger<MyClass>>(); // logger for sender
logger.Warning("My warning message with {arg1}, {arg2} and structure logging", arg1, arg2);
```

Read more about [logging here](https://github.com/teoadal/velo/wiki/Logger).

### Resolve settings as object

```cs
var mySettings = _dependencyProvider.GetService<MySettings>(); // from file on other source
```

Read more about [settings here](https://github.com/teoadal/velo/wiki/Configuration).

### Simple mapping

```cs
var mapper = _dependencyProvider.GetService<IMapper<Boo>>(); // singleton in runtime
var boo = mapper.Map(foo);
```

### Mediator (or CQRS)

```cs
var emitter = _dependencyProvider.GetService<IEmitter>(); // mediator
var answer = await emitter.Ask<Foo>(query);  // ask question and receive answer
await emitter.Execute(command);              // execute command 
await emitter.Publish(notification);         // publish notification
```

Read more about [CQRS here](https://github.com/teoadal/velo/wiki/Mediator-(CQRS)).

### Json serializer and deserializer

```cs
var jsonConverter = _dependencyProvider.GetService<JConverter>();
var deserialized = jsonConverter.Deserialize<Foo>("{ ... }");     // deserialization
var serialized = jsonConverter.Serialize(deserialized);           // serialization
```