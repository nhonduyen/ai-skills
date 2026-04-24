# Template: Repository Interface + Implementation

---

## Interface (Domain Layer)

**File:** `src/[ProjectName].Domain/Interfaces/I[EntityName]Repository.cs`

```csharp
namespace [ProjectName].Domain.Interfaces;

public interface I[EntityName]Repository
{
    Task<[EntityName]?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task AddAsync([EntityName] entity, CancellationToken cancellationToken = default);
    Task UpdateAsync([EntityName] entity, CancellationToken cancellationToken = default);
    Task DeleteAsync([EntityName] entity, CancellationToken cancellationToken = default);
    // TODO: Add domain-specific query methods as needed
    // Task<IReadOnlyList<[EntityName]>> GetByAsync([Criteria] criteria, CancellationToken ct = default);
}
```

---

## Implementation (Infrastructure Layer)

**File:** `src/[ProjectName].Infrastructure/Persistence/Repositories/[EntityName]Repository.cs`

```csharp
namespace [ProjectName].Infrastructure.Persistence.Repositories;

public class [EntityName]Repository : I[EntityName]Repository
{
    private readonly ApplicationDbContext _context;

    public [EntityName]Repository(ApplicationDbContext context) => _context = context;

    public async Task<[EntityName]?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
        => await _context.[EntityName]s
            // TODO: Add Include() for navigation properties needed for domain operations
            .FirstOrDefaultAsync(x => x.Id == id, cancellationToken);

    public async Task AddAsync([EntityName] entity, CancellationToken cancellationToken = default)
        => await _context.[EntityName]s.AddAsync(entity, cancellationToken);

    public Task UpdateAsync([EntityName] entity, CancellationToken cancellationToken = default)
    {
        _context.[EntityName]s.Update(entity);
        return Task.CompletedTask;
    }

    public Task DeleteAsync([EntityName] entity, CancellationToken cancellationToken = default)
    {
        _context.[EntityName]s.Remove(entity);
        return Task.CompletedTask;
    }
}
```

**Register in DI:**

```csharp
// src/[ProjectName].Infrastructure/DependencyInjection.cs
services.AddScoped<I[EntityName]Repository, [EntityName]Repository>();
```

---

## Fully Filled Example: OrderRepository

```csharp
// IOrderRepository.cs — Domain layer
namespace Orders.Domain.Interfaces;

public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<Order?> GetByIdWithItemsAsync(Guid id, CancellationToken cancellationToken = default);
    Task<IReadOnlyList<Order>> GetByCustomerIdAsync(Guid customerId, CancellationToken cancellationToken = default);
    Task AddAsync(Order order, CancellationToken cancellationToken = default);
    Task UpdateAsync(Order order, CancellationToken cancellationToken = default);
}
```

```csharp
// OrderRepository.cs — Infrastructure layer
namespace Orders.Infrastructure.Persistence.Repositories;

public class OrderRepository : IOrderRepository
{
    private readonly ApplicationDbContext _context;

    public OrderRepository(ApplicationDbContext context) => _context = context;

    public async Task<Order?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
        => await _context.Orders
            .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);

    public async Task<Order?> GetByIdWithItemsAsync(Guid id, CancellationToken cancellationToken = default)
        => await _context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);

    public async Task<IReadOnlyList<Order>> GetByCustomerIdAsync(
        Guid customerId,
        CancellationToken cancellationToken = default)
        => await _context.Orders
            .Where(o => o.CustomerId == customerId)
            .OrderByDescending(o => o.CreatedAt)
            .ToListAsync(cancellationToken);

    public async Task AddAsync(Order order, CancellationToken cancellationToken = default)
        => await _context.Orders.AddAsync(order, cancellationToken);

    public Task UpdateAsync(Order order, CancellationToken cancellationToken = default)
    {
        _context.Orders.Update(order);
        return Task.CompletedTask;
    }
}
```

> Note: Repositories are for **commands** (write operations). For read-only **queries**, query the `IApplicationDbContext` directly in the query handler — this gives you full projection control and avoids unnecessary entity loading.
