## Query

Query is class or _struct_, that [implemented IQuery](https://github.com/teoadal/velo/blob/master/src/Velo/CQRS/Queries/IQuery.cs) generic interface. TResult - type of query result.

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
      .AddQueryProcessor<Query, IBooRepository, Boo>((query, repository) => repository.Get(query.Id))
      .AddQueryProcessor<Query, Boo>(query => closure.Get(query.Payload))
```

### Ask a query

```cs
var emitter = _dependencyProvider.GetRequiredService<Emitter>();
Boo result = await emitter.Ask<Query>(new Query(booId));
```

Or you can ask query without memory allocation for boxing (if you use a struct):

```cs
var emitter = _dependencyProvider.GetRequiredService<Emitter>();
Boo result = await emitter.Ask<StructQuery, Boo>(new StructQuery(booId));
```

## Notification

Notification is class or _struct_, that implemented [INotification](https://github.com/teoadal/velo/blob/master/src/Velo/CQRS/Notifications/INotification.cs) interface.

### Add notification processor

```cs
var dependencyProvider = new DependencyCollection()
     .AddEmitter()
     .AddNotificationProcessor<NotificationProcessor>()
```

### Publish notification

```cs
var emitter = _dependencyProvider.GetRequiredService<Emitter>();
await emitter.Publish(new Notification());
```

If you don't known a notification type, use method Send:

```cs
var emitter = _dependencyProvider.GetRequiredService<Emitter>();
INotification notification = notificationBuilder.Create(someModel);
await emitter.Send(notification);
```

Use [ParallelAttribute](https://github.com/teoadal/velo/blob/master/src/Velo/Threading/ParallelAttribute.cs) with your [notification class](https://github.com/teoadal/velo/blob/master/src/Velo.TestsModels/Emitting/Parallel/ParallelNotification.cs) for use parallel notification processing.

## Command

Command is class or _struct_, that implemented [ICommand](https://github.com/teoadal/velo/blob/master/src/Velo/CQRS/Commands/ICommand.cs) interface.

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

### Execute command

```cs
var emitter = _dependencyProvider.GetRequiredService<Emitter>();
await emitter.Execute(new Command());
```

If you don't known a command type, use method Send:

```cs
var emitter = _dependencyProvider.GetRequiredService<Emitter>();
ICommand command = commandBuilder.Create(someModel);
await emitter.Send(command);
```