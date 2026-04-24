# Template: Command + Handler + Validator

Use for write operations: Create, Update, Delete, or custom domain actions.

---

## Command

**File:** `src/[ProjectName].Application/Features/[EntityName]s/Commands/[Verb][EntityName]/[Verb][EntityName]Command.cs`

```csharp
namespace [ProjectName].Application.Features.[EntityName]s.Commands.[Verb][EntityName];

public record [Verb][EntityName]Command(
    // TODO: Input properties
    // Guid [EntityName]Id,
    // string Name,
    // decimal Price,
) : IRequest<Result<Guid>>; // Change Guid to void / bool / custom DTO as needed
```

---

## Handler

**File:** `src/[ProjectName].Application/Features/[EntityName]s/Commands/[Verb][EntityName]/[Verb][EntityName]CommandHandler.cs`

```csharp
namespace [ProjectName].Application.Features.[EntityName]s.Commands.[Verb][EntityName];

public class [Verb][EntityName]CommandHandler : IRequestHandler<[Verb][EntityName]Command, Result<Guid>>
{
    private readonly I[EntityName]Repository _repository;
    private readonly IUnitOfWork _unitOfWork;

    public [Verb][EntityName]CommandHandler(
        I[EntityName]Repository repository,
        IUnitOfWork unitOfWork)
    {
        _repository = repository;
        _unitOfWork = unitOfWork;
    }

    public async Task<Result<Guid>> Handle(
        [Verb][EntityName]Command request,
        CancellationToken cancellationToken)
    {
        // TODO: Implement handler logic
        // 1. Load entity (for update/delete operations)
        // var entity = await _repository.GetByIdAsync(request.Id, cancellationToken);
        // if (entity is null) return Result.Failure<Guid>($"[EntityName] {request.Id} not found.");

        // 2. Call domain method
        // entity.[DomainMethod](...);

        // 3. Persist and commit
        // await _unitOfWork.SaveChangesAsync(cancellationToken);

        return Result.Success(Guid.Empty /* replace with actual ID */);
    }
}
```

---

## Validator

**File:** `src/[ProjectName].Application/Features/[EntityName]s/Commands/[Verb][EntityName]/[Verb][EntityName]CommandValidator.cs`

```csharp
namespace [ProjectName].Application.Features.[EntityName]s.Commands.[Verb][EntityName];

public class [Verb][EntityName]CommandValidator : AbstractValidator<[Verb][EntityName]Command>
{
    public [Verb][EntityName]CommandValidator()
    {
        // TODO: Add validation rules
        // RuleFor(x => x.Name).NotEmpty().MaximumLength(200);
        // RuleFor(x => x.Price).GreaterThan(0);
    }
}
```

---

## Fully Filled Example: Create Product

```csharp
// CreateProductCommand.cs
namespace Catalog.Application.Features.Products.Commands.CreateProduct;

public record CreateProductCommand(
    string Name,
    string Description,
    decimal Price,
    string Currency,
    Guid CategoryId
) : IRequest<Result<Guid>>;
```

```csharp
// CreateProductCommandHandler.cs
namespace Catalog.Application.Features.Products.Commands.CreateProduct;

public class CreateProductCommandHandler : IRequestHandler<CreateProductCommand, Result<Guid>>
{
    private readonly IProductRepository _repository;
    private readonly IUnitOfWork _unitOfWork;

    public CreateProductCommandHandler(IProductRepository repository, IUnitOfWork unitOfWork)
    {
        _repository = repository;
        _unitOfWork = unitOfWork;
    }

    public async Task<Result<Guid>> Handle(
        CreateProductCommand request,
        CancellationToken cancellationToken)
    {
        var price = Money.Of(request.Price, request.Currency);
        var product = Product.Create(request.Name, request.Description, price, request.CategoryId);

        await _repository.AddAsync(product, cancellationToken);
        await _unitOfWork.SaveChangesAsync(cancellationToken);

        return Result.Success(product.Id);
    }
}
```

```csharp
// CreateProductCommandValidator.cs
namespace Catalog.Application.Features.Products.Commands.CreateProduct;

public class CreateProductCommandValidator : AbstractValidator<CreateProductCommand>
{
    public CreateProductCommandValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Product name is required.")
            .MaximumLength(200).WithMessage("Product name must not exceed 200 characters.");

        RuleFor(x => x.Description)
            .MaximumLength(2000);

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be greater than zero.");

        RuleFor(x => x.Currency)
            .NotEmpty()
            .Length(3).WithMessage("Currency must be a 3-letter ISO code.");

        RuleFor(x => x.CategoryId)
            .NotEmpty().WithMessage("Category is required.");
    }
}
```
