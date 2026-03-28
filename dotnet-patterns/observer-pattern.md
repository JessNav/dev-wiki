# Observer Pattern

## Purpose
1. Notify multiple subscribers when an event occurs.

## Common Uses
- Event-driven systems
- SignalR notifications.

## Examples
### ExampleDescription
```csharp
public class EventPublisher
{
    public event Action<string> OnEvent;
    public void Publish(string message) => OnEvent?.Invoke(message);
}

```