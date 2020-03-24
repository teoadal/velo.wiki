# Logger

```cs
var dependencies = new DependencyCollection()
     .AddLogger()                                // add logger service
     .AddDefaultConsoleLogWriter(LogLevel.Debug) // write logs to console output
     .AddDefaultFileLogWriter("mylogs.log")      // write logs to file
     .AddDefaultLogEnrichers()                   // log level, sender, timestamp
```

## Resolve logger

```cs
var logger = _dependencyProvider.GetService<ILogger<BooRepository>>();
```

## Write logs

```cs
_logger.Debug("My log message with {arg1}, {arg2} and more", arg1, arg2);
```