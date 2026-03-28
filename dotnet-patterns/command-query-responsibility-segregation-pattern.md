# Command Query Responsibility Segregation (CQRS) Pattern

## Purpose
1. Separate read and write operations for scalability and clarity.

## Common Uses
- Large systems with complex queries and commands.
- Often implemented with MediatR in ASP.NET Core

## Examples
### Create and Get Order
```csharp
// Command
public record CreateOrderCommand(string ProductId, int Quantity);

// Query
public record GetOrdersQuery();
```

## Usage
```csharp
// Add code here
```