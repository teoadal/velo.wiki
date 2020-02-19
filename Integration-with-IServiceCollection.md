## Install package from nuget

For integration with Microsoft.Extensions.DependencyInjection.IServiceCollection, install Velo.Extensions.DependencyInjection [from nuget](https://www.nuget.org/packages/Velo.Extensions.DependencyInjection):

```ini
Install-Package Velo.Extensions.DependencyInjection
```

## Add emitter (mediator or CQRS functionality)

Emitter is main class for routing your commands, queries or notification.

```cs
var serviceCollection = new ServiceCollection()
      .AddEmitter()
      .AddQueryBehaviour<QueryBehaviour>(ServiceLifetime.Scoped)
      .AddQueryProcessor<QueryProcessor>() // also added pre/post processor
      .AddCommandBehaviour<CommandBehaviour>() // default lifetime - singleton
      .AddCommandProcessor<CommandProcessor>() // also added pre/post-processor
      .AddNotificationProcessor<NotificationProcessor>()
```

## Add JsonConverter

```cs
var serviceCollection = new ServiceCollection()
      .AddJsonConverter();
```

## Build DependencyProvider from IServiceCollection

All service descriptors can be cloned to DependencyProvider.

```cs
DependencyProvider dependencyProvider = new ServiceProvider()
      .AddEmitter()
      .AddJsonConverter()
      ...
      .BuildDependencyProvider();
```

