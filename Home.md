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