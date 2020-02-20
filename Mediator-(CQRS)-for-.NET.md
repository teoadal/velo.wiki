## Query

### Add query pipeline

```cs
var dependencyProvider = new DependencyCollection()
      .AddEmitter()
      .AddQueryPreProcessor<PreProcessor>()
      .AddQueryProcessor<Processor>()
      .AddQueryPostProcessor<PostProcessor>(DependencyLifetime.Scoped)
      .AddScoped(typeof(IQueryBehaviour<>), typeof(MeasureBehaviour<>))
```

### Add action query processor with context

```cs
var dependencyProvider = new DependencyCollection()
      .AddEmitter()
      .AddQueryProcessor<Query, IBooRepository, Boo>((query, repository) => repository.Get(query.Payload))
      .AddQueryProcessor<Query, Boo>(query => closure.Get(query.Payload))
```

## Notification

### Add notification processor

```cs
var dependencyProvider = new DependencyCollection()
     .AddEmitter()
     .AddNotificationProcessor<NotificationProcessor>()
```

## Command

### Add command pipeline

```cs
var dependencyProvider = new DependencyCollection()
     .AddEmitter()
     .AddCommandBehaviour<Behaviour>()
     .AddCommandProcessor<PreProcessor>()
     .AddCommandProcessor<Processor>()
     .AddCommandProcessor<PostProcessor>()
```
### Add action command processor with context

```cs
var dependencyProvider = new DependencyCollection()
     .AddEmitter()
     .AddCommandProcessor<Command, IBooRepository>((cmd, repository) => repository.AddElement(new Boo(cmd.Id)))
     .AddCommandProcessor<Command>(cmd => closure.AddElement(new Boo(cmd.Id)))
```