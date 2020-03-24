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

### Structure logging

```cs
var logger = _dependencyProvider.GetService<ILogger<MyClass>>(); // logger for sender
logger.Warning("My warning message with {arg1}, {arg2} and structure logging", arg1, arg2);
```

### Resolve settings as object

```cs
var mySettings = _dependencyProvider.GetService<MySettings>(); // from file on other source
```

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

### Json serializer and deserializer

```cs
var jsonConverter = _dependencyProvider.GetService<JConverter>();
var deserialized = jsonConverter.Deserialize<Foo>("{ ... }");     // deserialization
var serialized = jsonConverter.Serialize(deserialized);           // serialization
```