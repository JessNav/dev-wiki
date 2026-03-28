# Decorator Pattern

## Purpose
1. Add behavior to objects dynamically without modifying their code.

## Common Uses
- Logging
- caching
- validation wrappers

## Examples
### ExampleDescription
```csharp
public interface IService { void Execute(); }

public class BaseService : IService
{
    public void Execute() => Console.WriteLine("Executing service...");
}

public class LoggingDecorator : IService
{
    private readonly IService _inner;
    public LoggingDecorator(IService inner) => _inner = inner;

    public void Execute()
    {
        Console.WriteLine("Logging start...");
        _inner.Execute();
        Console.WriteLine("Logging end...");
    }
}
```

## Usage
```csharp
// Add code here
```