# Integration with IServiceCollection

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
      .AddQueryBehaviour<Behaviour>()
      .AddQueryProcessor<PreProcessor>()
      .AddQueryProcessor<Processor>()
      .AddNotificationProcessor<NotificationProcessor>()
```

