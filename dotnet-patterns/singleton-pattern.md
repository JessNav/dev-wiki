# Singleton Pattern

## Purpose
1. Ensure only one instance of a class exists.
2. Provide a global access point.

## Common Uses
- Configuration services
- logging
- caching

## Examples
### App Conifiguration
```csharp
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _instance =
        new Lazy<AppConfig>(() => new AppConfig());

    public static AppConfig Instance => _instance.Value;

    public string ConnectionString { get; private set; }

    private AppConfig()
    {
        ConnectionString = "Server=.;Database=AppDb;Trusted_Connection=True;";
    }
}
```

### Usage in Startup.cs
```csharp
services.AddSingleton(AppConfig.Instance);
```

