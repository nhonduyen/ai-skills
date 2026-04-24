# Template: Domain Entity

**File:** `src/[ProjectName].Domain/Entities/[EntityName].cs`

```csharp
namespace [ProjectName].Domain.Entities;

public class [EntityName]
{
    // Private backing field for collections (encapsulation)
    private readonly List<[ChildEntity]> _[childEntities] = [];

    // Properties — private setters enforce mutation through domain methods
    public Guid Id { get; private set; }
    // TODO: Add properties
    // public string Name { get; private set; } = string.Empty;
    // public [ValueObject] [Property] { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public DateTime? UpdatedAt { get; private set; }

    // Read-only collection exposure
    public IReadOnlyList<[ChildEntity]> [ChildEntities] => _[childEntities].AsReadOnly();

    private [EntityName]() { } // EF Core parameterless constructor

    // Static factory method — enforces invariants at creation
    public static [EntityName] Create(/* required params */)
    {
        // TODO: Validate and set initial state
        return new [EntityName]
        {
            Id = Guid.NewGuid(),
            CreatedAt = DateTime.UtcNow,
        };
    }

    // Domain methods — express business operations, not CRUD
    public void [BusinessOperation](/* params */)
    {
        // Guard against invalid state transitions
        // TODO: Add business rule checks

        // Mutate state
        // TODO: Update properties
        UpdatedAt = DateTime.UtcNow;

        // Raise domain event if needed
        // AddDomainEvent(new [EntityName][OperationPastTense]Event(Id, ...));
    }
}
```

---

## Fully Filled Example: Product Entity

```csharp
// src/Catalog.Domain/Entities/Product.cs
namespace Catalog.Domain.Entities;

public class Product
{
    public Guid Id { get; private set; }
    public string Name { get; private set; } = string.Empty;
    public string Description { get; private set; } = string.Empty;
    public Money Price { get; private set; } = Money.Zero;
    public int StockQuantity { get; private set; }
    public bool IsActive { get; private set; }
    public Guid CategoryId { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public DateTime? UpdatedAt { get; private set; }

    private Product() { }

    public static Product Create(string name, string description, Money price, Guid categoryId)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(name);
        ArgumentNullException.ThrowIfNull(price);

        return new Product
        {
            Id = Guid.NewGuid(),
            Name = name,
            Description = description,
            Price = price,
            StockQuantity = 0,
            IsActive = true,
            CategoryId = categoryId,
            CreatedAt = DateTime.UtcNow,
        };
    }

    public void UpdateDetails(string name, string description)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(name);
        Name = name;
        Description = description;
        UpdatedAt = DateTime.UtcNow;
    }

    public void UpdatePrice(Money newPrice)
    {
        ArgumentNullException.ThrowIfNull(newPrice);
        Price = newPrice;
        UpdatedAt = DateTime.UtcNow;
    }

    public void AddStock(int quantity)
    {
        if (quantity <= 0)
            throw new DomainException("Stock quantity to add must be positive.");
        StockQuantity += quantity;
        UpdatedAt = DateTime.UtcNow;
    }

    public void Deactivate()
    {
        IsActive = false;
        UpdatedAt = DateTime.UtcNow;
    }
}
```
