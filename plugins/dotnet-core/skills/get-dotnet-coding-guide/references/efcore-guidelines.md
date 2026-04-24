# EF Core Performance Guidelines

## Rule 1: AsNoTracking() for All Read-Only Queries

Tracking adds overhead (change tracking, identity resolution). Read-only queries must skip it.

```csharp
// Wrong — tracking a query that only reads data
var products = await _context.Products
    .Where(p => p.CategoryId == categoryId)
    .ToListAsync(cancellationToken);

// Correct
var products = await _context.Products
    .AsNoTracking()
    .Where(p => p.CategoryId == categoryId)
    .ToListAsync(cancellationToken);
```

Set as the global default for read-only DbContexts:
```csharp
// In DbContext options for the read model
options.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking);
```

---

## Rule 2: Always Project with .Select() — Never Load Full Entities

Loading a full entity and then mapping it in memory is always slower than a server-side projection.

```csharp
// Wrong — loads entire entity graph, then discards most of it
var entities = await _context.Products
    .AsNoTracking()
    .Where(p => p.CategoryId == categoryId)
    .ToListAsync(cancellationToken);

var dtos = entities.Select(p => new ProductDto(p.Id, p.Name, p.Price)).ToList();

// Correct — projection is translated to SQL SELECT with only needed columns
var dtos = await _context.Products
    .AsNoTracking()
    .Where(p => p.CategoryId == categoryId)
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync(cancellationToken);
```

---

## Rule 3: No Lazy Loading

Lazy loading (virtual navigation properties or `UseLazyLoadingProxies`) causes N+1 queries silently.

```csharp
// Wrong configuration
services.AddDbContext<AppDbContext>(opts =>
    opts.UseLazyLoadingProxies()    // ← never use this
        .UseSqlServer(connectionString));

// Wrong entity design (with LazyLoadingProxies)
public virtual ICollection<OrderItem> Items { get; set; }

// Correct — explicit eager loading where needed
var order = await _context.Orders
    .Include(o => o.Items)
    .ThenInclude(i => i.Product)
    .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);
```

---

## Rule 4: Avoid N+1 Queries

N+1 happens when a loop triggers additional DB calls per iteration.

```csharp
// Wrong — N+1: one query to get orders, then one query per order for items
var orders = await _context.Orders.ToListAsync();
foreach (var order in orders)
{
    var items = await _context.OrderItems
        .Where(i => i.OrderId == order.Id)
        .ToListAsync(); // one query per order
}

// Correct — single query with Include, or a projection
var orders = await _context.Orders
    .AsNoTracking()
    .Include(o => o.Items)
    .ToListAsync(cancellationToken);

// Or better — flat projection (no Include needed)
var orderDtos = await _context.Orders
    .AsNoTracking()
    .Select(o => new OrderSummaryDto(
        o.Id,
        o.Items.Count,
        o.Items.Sum(i => i.LineTotal)
    ))
    .ToListAsync(cancellationToken);
```

---

## Rule 5: Use AsSplitQuery() for Multi-Include Queries

Multiple `Include` calls on collections cause a Cartesian explosion (row count multiplies per join).

```csharp
// Risky — Cartesian explosion if Orders has many Items AND many Payments
var orders = await _context.Orders
    .Include(o => o.Items)
    .Include(o => o.Payments)
    .ToListAsync(cancellationToken);

// Correct — split into separate queries
var orders = await _context.Orders
    .Include(o => o.Items)
    .Include(o => o.Payments)
    .AsSplitQuery()
    .ToListAsync(cancellationToken);
```

---

## Rule 6: Use Compiled Queries for Hot Paths

Compiled queries skip LINQ expression tree compilation on each call.

```csharp
// Define once as a static field
private static readonly Func<AppDbContext, Guid, Task<ProductDto?>> GetProductByIdCompiled =
    EF.CompileAsyncQuery((AppDbContext ctx, Guid id) =>
        ctx.Products
            .AsNoTracking()
            .Where(p => p.Id == id)
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .FirstOrDefault());

// Invoke in the handler
public async Task<ProductDto?> Handle(GetProductByIdQuery request, CancellationToken ct)
    => await GetProductByIdCompiled(_context, request.ProductId);
```

---

## Rule 7: Efficient Pagination

Never `.Skip().Take()` after `.ToList()`. Pagination must be server-side.

```csharp
// Wrong — loads everything, then paginates in memory
var all = await _context.Products.ToListAsync();
var page = all.Skip((pageNumber - 1) * pageSize).Take(pageSize).ToList();

// Correct — server-side pagination
var totalCount = await _context.Products
    .Where(p => p.CategoryId == categoryId)
    .CountAsync(cancellationToken);

var items = await _context.Products
    .AsNoTracking()
    .Where(p => p.CategoryId == categoryId)
    .OrderBy(p => p.Name)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .Select(p => new ProductListDto(p.Id, p.Name, p.Price))
    .ToListAsync(cancellationToken);

return new PaginatedList<ProductListDto>(items, totalCount, pageNumber, pageSize);
```

---

## Rule 8: Bulk Operations

For batch updates/deletes, use EF Core 7+ ExecuteUpdateAsync / ExecuteDeleteAsync (or Dapper for complex SQL).

```csharp
// Wrong — loads all entities into memory to update a field
var products = await _context.Products
    .Where(p => p.CategoryId == categoryId)
    .ToListAsync();

foreach (var p in products) p.IsActive = false;
await _context.SaveChangesAsync();

// Correct — single UPDATE SQL, no entities loaded into memory
await _context.Products
    .Where(p => p.CategoryId == categoryId)
    .ExecuteUpdateAsync(
        s => s.SetProperty(p => p.IsActive, false),
        cancellationToken);

// Correct bulk delete
await _context.Products
    .Where(p => p.CategoryId == categoryId && !p.IsActive)
    .ExecuteDeleteAsync(cancellationToken);
```

---

## Rule 9: Entity Configuration — Always Explicit

Configure entity mappings in `IEntityTypeConfiguration<T>` classes, never via data annotations on domain entities.

```csharp
// Wrong — data annotations pollute the domain entity
public class Product
{
    [Key]
    public Guid Id { get; set; }
    [MaxLength(200)]
    [Required]
    public string Name { get; set; }
}

// Correct — configuration in Infrastructure layer
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.HasKey(p => p.Id);

        builder.Property(p => p.Name)
            .HasMaxLength(200)
            .IsRequired();

        builder.Property(p => p.Price)
            .HasPrecision(18, 2);

        builder.HasIndex(p => p.CategoryId);

        // Value object owned entity
        builder.OwnsOne(p => p.Price, money =>
        {
            money.Property(m => m.Amount).HasColumnName("Price").HasPrecision(18, 2);
            money.Property(m => m.Currency).HasColumnName("Currency").HasMaxLength(3);
        });
    }
}
```

---

## Rule 10: Index Strategy

Index all columns that appear in WHERE, ORDER BY, or JOIN conditions on large tables.

```csharp
builder.HasIndex(p => p.CategoryId);                          // WHERE p.CategoryId = ?
builder.HasIndex(p => new { p.CategoryId, p.IsActive });      // WHERE p.CategoryId = ? AND p.IsActive = 1
builder.HasIndex(p => p.CreatedAt).IsDescending();            // ORDER BY p.CreatedAt DESC
builder.HasIndex(p => p.ExternalId).IsUnique();               // unique business key
```

---

## Rule 11: CancellationToken Everywhere

Pass CancellationToken through every async EF Core call to support request cancellation.

```csharp
// Wrong
await _context.Products.ToListAsync();

// Correct
await _context.Products.ToListAsync(cancellationToken);
```
