[![NuGet](https://img.shields.io/nuget/v/velo.extensions.dependencyinjection.svg)](https://www.nuget.org/packages/velo.extensions.dependencyinjection) 
[![NuGet](https://img.shields.io/nuget/dt/velo.extensions.dependencyinjection.svg)](https://www.nuget.org/packages/velo.extensions.dependencyinjection)

## Install package from nugget

For integration with Microsoft [IServiceCollection](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-3.1), install package [from NuGet](https://www.nuget.org/packages/Velo.Extensions.DependencyInjection):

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
      .AddCommandBehaviour<CommandBehaviour<Command>>() // default lifetime - singleton
      .AddScoped(typeof(ICommandBehaviour<>), typeof(CommandBehaviour<>)) // or configure
      .AddCommandProcessor<CommandProcessor>() // also added pre/post-processor
      .AddNotificationProcessor<NotificationProcessor>()
```

## Add json converter

```cs
var serviceCollection = new ServiceCollection()
      .AddJsonConverter();
```

## Add logger

```cs
var serviceCollection = new ServiceCollection()
      .AddLogging()
      .AddDefaultConsoleLogWriter(LogLevel.Warning)  // write warning logs to console output
      .AddDefaultLogEnrichers()                      // log level, timestamp, sender

```

## Add simple mapper

```cs
var serviceCollection = new ServiceCollection()
      .AddMapper();
```

## Build DependencyProvider from IServiceCollection

All service descriptors can be cloned to DependencyProvider.

```cs
DependencyProvider dependencyProvider = new ServiceCollection()
      .AddEmitter()
      .AddJsonConverter()
      ...
      .BuildDependencyProvider();
```

You can build DependencyProvider as service to IServiceCollection.

```cs
IServiceProvider serviceProvider = new ServiceCollection()
      .AddDependencyProvider(dependencies => dependencies
            .AddEmitter())
      .BuildServiceProvider();

var dependencyProvider = serviceProvider.GetRequiredService<DependencyProvider>();
var yourClass = dependencyProvider.Activate<YourClass>();
```

Now, you can use full functionality of [DependencyProvider](https://github.com/teoadal/velo/blob/master/src/Velo/DependencyInjection/DependencyProvider.cs) inside your IServiceProvider.