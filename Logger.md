# Logger

## Install logger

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