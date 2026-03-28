# Repository Pattern

## Purpose
1. Abstract data access logic, making it easier to swap data sources.

## Common Uses
- Encapsulating EF Core queries.

## Examples
### Notifications
```csharp
public interface IProductRepository
{
    Task<IEnumerable<Product>> GetAllAsync();
}

public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;
    public ProductRepository(AppDbContext context) => _context = context;

    public async Task<IEnumerable<Product>> GetAllAsync() =>
        await _context.Products.ToListAsync();
}
```

## Usage
```csharp
services.AddScoped<IProductRepository, ProductRepository>();
```