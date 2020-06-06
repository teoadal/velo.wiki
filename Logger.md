## Bootstrap

```cs
var dependencyProvider = new DependencyCollection()
     .AddLogger()                                // add logger infrastructure
     .AddDefaultConsoleLogWriter(LogLevel.Debug) // write logs to console output
     .AddDefaultFileLogWriter("mylogs.log")      // write logs to file
     .AddDefaultLogEnrichers()                   // log level, sender, timestamp
     .BuildProvider();
```

## Resolve logger

```cs
var logger = dependencyProvider.Get<ILogger<BooRepository>>();
```

## Write logs

```cs
_logger.Debug("My log message with {arg1}, {arg2} and more", arg1, arg2);
```