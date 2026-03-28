# Dependency Injection Pattern

## Purpose
1. Decouple object creation from usage.

## Common Uses
- Built-in DI container for services.

## Examples
### Repository DI into Service
```csharp
public class OrderService
{
    private readonly IProductRepository _repo;
    public OrderService(IProductRepository repo) => _repo = repo;
}
```

## Registration
```csharp
services.AddScoped<OrderService>();
```