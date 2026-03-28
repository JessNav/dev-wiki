# Mediator Pattern

## Purpose
1. Centralize communication between components to reduce coupling.

## Common Uses
- Request/response handling with MediatR.

## Examples
### ExampleDescription
```csharp
public record CreateUserCommand(string Name) : IRequest<bool>;

public class CreateUserHandler : IRequestHandler<CreateUserCommand, bool>
{
    public Task<bool> Handle(CreateUserCommand request, CancellationToken ct)
    {
        Console.WriteLine($"User {request.Name} created.");
        return Task.FromResult(true);
    }
}

```
