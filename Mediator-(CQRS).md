## Query

Query is a class or _struct_, that [implemented IQuery](https://github.com/teoadal/velo/blob/master/src/Velo/CQRS/Queries/IQuery.cs) generic interface. TResult - type of query result.

### Add query pipeline

```cs
var dependencyProvider = new DependencyCollection()
    .AddEmitter()                           // mediator infrastructure
    .AddQueryPreProcessor<PreProcessor>()   // one or more pre-processor(s)
    .AddQueryProcessor<Processor>()         // one processor
    .AddQueryPostProcessor<PostProcessor>(DependencyLifetime.Scoped)
    .AddScoped(typeof(IQueryBehaviour<>), typeof(MeasureBehaviour<>))
    .BuildProvider();
```

### Add action query processor

```cs
var dependencyProvider = new DependencyCollection()
    .AddEmitter()
    .AddQueryProcessor<Query, Boo>(query => closure.Get(query.Payload))
    .BuildProvider();
```

### Ask a query

```cs
var emitter = dependencyProvider.GetRequired<IEmitter>();
Boo result = await emitter.Ask<Query>(new Query(booId));
```

Or you can ask query without memory allocation for boxing (if you use a struct):

```cs
var emitter = dependencyProvider.GetRequired<IEmitter>();
Boo result = await emitter.Ask<StructQuery, Boo>(new StructQuery(booId));
```

## Notification

Notification is a class or _struct_, that implemented [INotification](https://github.com/teoadal/velo/blob/master/src/Velo/CQRS/Notifications/INotification.cs) interface.

### Add notification processor

```cs
var dependencyProvider = new DependencyCollection()
    .AddEmitter()
    .AddNotificationProcessor<NotificationProcessor>()
    .BuildProvider();
```

### Publish notification

```cs
var emitter = dependencyProvider.GetRequired<IEmitter>();
await emitter.Publish(new Notification());
```

If you don't know a notification type, use method Send:

```cs
var emitter = dependencyProvider.GetRequired<IEmitter>();
INotification notification = notificationBuilder.Create(someModel);
await emitter.Send(notification);
```

Use [ParallelAttribute](https://github.com/teoadal/velo/blob/master/src/Velo/Threading/ParallelAttribute.cs) with your [notification class](https://github.com/teoadal/velo/blob/master/src/Velo.TestsModels/Emitting/Parallel/ParallelNotification.cs) for use parallel notification processing.

## Command

Command is a class or _struct_, that implemented [ICommand](https://github.com/teoadal/velo/blob/master/src/Velo/CQRS/Commands/ICommand.cs) interface.

### Add command pipeline

```cs
var dependencyProvider = new DependencyCollection()
    .AddEmitter()
    .AddCommandBehaviour<Behaviour>()
    .AddCommandProcessor<PreProcessor>()
    .AddCommandProcessor<Processor>()
    .AddCommandProcessor<PostProcessor>()
    .BuildProvider();
```
### Add an action command processor

```cs
var dependencyProvider = new DependencyCollection()
    .AddEmitter()
    .AddCommandProcessor<Command>(cmd => closure.AddElement(new Boo(cmd.Id)))
    .BuildProvider();
```

### Execute command

```cs
var emitter = dependencyProvider.GetRequired<IEmitter>();
await emitter.Execute(new Command());
```

If you don't know a command type, use method Send:

```cs
var emitter = dependencyProvider.GetRequired<IEmitter>();
ICommand command = commandBuilder.Create(someModel);
await emitter.Send(command);
```