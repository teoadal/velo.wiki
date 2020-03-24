# Configuration (appsettings)

## Install configuration

```cs
var dependencies = new DependencyCollection()
     .AddSettings()                       // add configuration service
     .AddJsonSettings("appsettings.json") // settings from file
     .AddJsonSettings(provider => $"appsettings.{Environment}.json", required: false)
     .AddCommandLineSettings(args)        // settings from command line 
```

## Get settings

```cs
var settingsProvider = _dependencyProvider.GetRequiredService<ISettings>(); 

var connectionString = settingsProvider.Get("Database.ConnectionString");
var mySettings = settingsProvider.Get<MySettings>("MySettings");
var mySettingsEnabled = settingsProvider.Get<bool>("MySettings.Enabled");
```

## Bind settings

```cs
[Settings("Database")] // Mark class as SettingsAttribute with path
public class MySettings {
     public string ConnectionString { get; set; }
     public bool Enabled { get; set; }
     public TimeSpan Timeout { get; set; }
}
```

Resolve settings from DI-container:

```cs
var mySettings = _dependencyProvider.GetService<MySettings>();
```