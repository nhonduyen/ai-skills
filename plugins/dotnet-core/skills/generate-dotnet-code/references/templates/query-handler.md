# Template: Query + Handler

Use for read operations: GetById, GetList, Search, paginated list.

---

## Query and DTO

**File:** `src/[ProjectName].Application/Features/[EntityName]s/Queries/Get[EntityName]ById/Get[EntityName]ByIdQuery.cs`

```csharp
namespace [ProjectName].Application.Features.[EntityName]s.Queries.Get[EntityName]ById;

// Query — plain record, no logic
public record Get[EntityName]ByIdQuery(Guid [EntityName]Id) : IRequest<Result<[EntityName]DetailDto>>;

// DTO — flat projection, never expose domain entities
public record [EntityName]DetailDto(
    Guid Id,
    // TODO: Add DTO properties
    DateTime CreatedAt
);
```

---

## Handler

**File:** `src/[ProjectName].Application/Features/[EntityName]s/Queries/Get[EntityName]ById/Get[EntityName]ByIdQueryHandler.cs`

```csharp
namespace [ProjectName].Application.Features.[EntityName]s.Queries.Get[EntityName]ById;

public class Get[EntityName]ByIdQueryHandler
    : IRequestHandler<Get[EntityName]ByIdQuery, Result<[EntityName]DetailDto>>
{
    private readonly IApplicationDbContext _context;

    public Get[EntityName]ByIdQueryHandler(IApplicationDbContext context) => _context = context;

    public async Task<Result<[EntityName]DetailDto>> Handle(
        Get[EntityName]ByIdQuery request,
        CancellationToken cancellationToken)
    {
        var dto = await _context.[EntityName]s
            .AsNoTracking()
            .Where(x => x.Id == request.[EntityName]Id)
            .Select(x => new [EntityName]DetailDto(
                x.Id,
                // TODO: Map properties — select only what the DTO needs
                x.CreatedAt
            ))
            .FirstOrDefaultAsync(cancellationToken);

        return dto is null
            ? Result.Failure<[EntityName]DetailDto>($"[EntityName] {request.[EntityName]Id} not found.")
            : Result.Success(dto);
    }
}
```

---

## Fully Filled Example: GetProductById

```csharp
// GetProductByIdQuery.cs
namespace Catalog.Application.Features.Products.Queries.GetProductById;

public record GetProductByIdQuery(Guid ProductId) : IRequest<Result<ProductDetailDto>>;

public record ProductDetailDto(
    Guid Id,
    string Name,
    string Description,
    decimal Price,
    string Currency,
    bool IsActive,
    string CategoryName,
    int StockQuantity,
    DateTime CreatedAt
);
```

```csharp
// GetProductByIdQueryHandler.cs
namespace Catalog.Application.Features.Products.Queries.GetProductById;

public class GetProductByIdQueryHandler
    : IRequestHandler<GetProductByIdQuery, Result<ProductDetailDto>>
{
    private readonly IApplicationDbContext _context;

    public GetProductByIdQueryHandler(IApplicationDbContext context) => _context = context;

    public async Task<Result<ProductDetailDto>> Handle(
        GetProductByIdQuery request,
        CancellationToken cancellationToken)
    {
        var dto = await _context.Products
            .AsNoTracking()
            .Where(p => p.Id == request.ProductId && p.IsActive)
            .Select(p => new ProductDetailDto(
                p.Id,
                p.Name,
                p.Description,
                p.Price.Amount,
                p.Price.Currency,
                p.IsActive,
                p.Category.Name,   // EF Core translates to JOIN
                p.StockQuantity,
                p.CreatedAt
            ))
            .FirstOrDefaultAsync(cancellationToken);

        return dto is null
            ? Result.Failure<ProductDetailDto>($"Product {request.ProductId} not found.")
            : Result.Success(dto);
    }
}
```

---

## Paginated List Query Template

```csharp
// GetProductListQuery.cs
public record GetProductListQuery(
    string? SearchTerm,
    Guid? CategoryId,
    int PageNumber = 1,
    int PageSize = 20
) : IRequest<Result<PaginatedList<ProductListItemDto>>>;

public record ProductListItemDto(Guid Id, string Name, decimal Price, bool IsActive);
```

```csharp
// GetProductListQueryHandler.cs
public class GetProductListQueryHandler
    : IRequestHandler<GetProductListQuery, Result<PaginatedList<ProductListItemDto>>>
{
    private readonly IApplicationDbContext _context;

    public GetProductListQueryHandler(IApplicationDbContext context) => _context = context;

    public async Task<Result<PaginatedList<ProductListItemDto>>> Handle(
        GetProductListQuery request,
        CancellationToken cancellationToken)
    {
        var query = _context.Products
            .AsNoTracking()
            .Where(p => p.IsActive);

        if (!string.IsNullOrWhiteSpace(request.SearchTerm))
            query = query.Where(p => p.Name.Contains(request.SearchTerm));

        if (request.CategoryId.HasValue)
            query = query.Where(p => p.CategoryId == request.CategoryId.Value);

        var totalCount = await query.CountAsync(cancellationToken);

        var items = await query
            .OrderBy(p => p.Name)
            .Skip((request.PageNumber - 1) * request.PageSize)
            .Take(request.PageSize)
            .Select(p => new ProductListItemDto(p.Id, p.Name, p.Price.Amount, p.IsActive))
            .ToListAsync(cancellationToken);

        var paginatedList = new PaginatedList<ProductListItemDto>(
            items, totalCount, request.PageNumber, request.PageSize);

        return Result.Success(paginatedList);
    }
}
```
