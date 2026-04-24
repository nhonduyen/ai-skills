# Template: EF Core Entity Configuration

**File:** `src/[ProjectName].Infrastructure/Persistence/Configurations/[EntityName]Configuration.cs`

```csharp
namespace [ProjectName].Infrastructure.Persistence.Configurations;

public class [EntityName]Configuration : IEntityTypeConfiguration<[EntityName]>
{
    public void Configure(EntityTypeBuilder<[EntityName]> builder)
    {
        builder.HasKey(x => x.Id);

        // TODO: Configure properties
        // builder.Property(x => x.Name)
        //     .HasMaxLength(200)
        //     .IsRequired();

        // TODO: Configure value objects as owned entities
        // builder.OwnsOne(x => x.Price, money =>
        // {
        //     money.Property(m => m.Amount)
        //         .HasColumnName("Price")
        //         .HasPrecision(18, 2)
        //         .IsRequired();
        //     money.Property(m => m.Currency)
        //         .HasColumnName("Currency")
        //         .HasMaxLength(3)
        //         .IsRequired();
        // });

        // TODO: Configure indexes
        // builder.HasIndex(x => x.[PropertyName]);
        // builder.HasIndex(x => new { x.[Prop1], x.[Prop2] });

        // TODO: Configure relationships
        // builder.HasMany(x => x.[Children])
        //     .WithOne(c => c.[Parent])
        //     .HasForeignKey(c => c.[ParentId])
        //     .OnDelete(DeleteBehavior.Cascade);

        // Soft delete filter (if using)
        // builder.HasQueryFilter(x => !x.IsDeleted);

        builder.ToTable("[TableName]");
    }
}
```

**Register in DbContext:**

```csharp
// In ApplicationDbContext.OnModelCreating:
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
    base.OnModelCreating(modelBuilder);
}
```

---

## Fully Filled Example: ProductConfiguration

```csharp
// src/Catalog.Infrastructure/Persistence/Configurations/ProductConfiguration.cs
namespace Catalog.Infrastructure.Persistence.Configurations;

public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.HasKey(p => p.Id);

        builder.Property(p => p.Name)
            .HasMaxLength(200)
            .IsRequired();

        builder.Property(p => p.Description)
            .HasMaxLength(2000);

        // Value object: Money mapped as owned entity
        builder.OwnsOne(p => p.Price, money =>
        {
            money.Property(m => m.Amount)
                .HasColumnName("Price")
                .HasPrecision(18, 2)
                .IsRequired();
            money.Property(m => m.Currency)
                .HasColumnName("Currency")
                .HasMaxLength(3)
                .IsRequired();
        });

        builder.Property(p => p.StockQuantity)
            .IsRequired()
            .HasDefaultValue(0);

        builder.Property(p => p.IsActive)
            .IsRequired()
            .HasDefaultValue(true);

        builder.Property(p => p.CreatedAt)
            .IsRequired();

        // Relationships
        builder.HasOne<Category>()
            .WithMany()
            .HasForeignKey(p => p.CategoryId)
            .OnDelete(DeleteBehavior.Restrict);

        // Indexes
        builder.HasIndex(p => p.CategoryId);
        builder.HasIndex(p => new { p.CategoryId, p.IsActive });
        builder.HasIndex(p => p.Name);

        // Only show active products by default
        builder.HasQueryFilter(p => p.IsActive);

        builder.ToTable("Products");
    }
}
```
