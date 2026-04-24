# .NET Core General Guidelines

These guidelines apply across all layers of a .NET Core Clean Architecture project.

---

## 1. CQRS Separation

Every operation is either a Command (writes, may change state) or a Query (reads, never changes state).

- **Commands**: `CreateOrderCommand`, `UpdateProductCommand`, `DeleteUserCommand`
- **Queries**: `GetOrderByIdQuery`, `GetProductListQuery`, `SearchCustomersQuery`
- Never mix reads and writes in a single handler

---

## 2. MediatR Convention

- One `IRequest<TResponse>` type per use case (one file per command/query)
- One handler per request type (`IRequestHandler<TRequest, TResponse>`)
- Cross-cutting concerns go in `IPipelineBehavior<TRequest, TResponse>` (not in handlers)

Standard pipeline order:
```
Request → LoggingBehaviour → ValidationBehaviour → Handler → Response
```

---

## 3. Error Handling Philosophy

- Use `Result<T>` pattern for expected business failures (not found, validation, domain rule violation)
- Use exceptions only for truly unexpected infrastructure failures (DB down, network error)
- Never return `null` from a handler — return `Result.Failure` instead
- Never throw domain exceptions across layer boundaries — convert to Result at the application layer boundary

---

## 4. Naming Conventions

| Artifact | Convention | Example |
|---|---|---|
| Command | `Verb + Noun + "Command"` | `CreateOrderCommand` |
| Query | `Verb + Noun + "Query"` | `GetOrderByIdQuery` |
| Command Handler | `CommandName + "Handler"` | `CreateOrderCommandHandler` |
| Query Handler | `QueryName + "Handler"` | `GetOrderByIdQueryHandler` |
| Validator | `CommandName + "Validator"` | `CreateOrderCommandValidator` |
| DTO | Noun + `"Dto"` | `OrderDetailDto`, `ProductListItemDto` |
| Repository Interface | `"I" + EntityName + "Repository"` | `IOrderRepository` |
| Repository Implementation | `EntityName + "Repository"` | `OrderRepository` |
| EF Config | `EntityName + "Configuration"` | `OrderConfiguration` |

---

## 5. Folder Structure per Feature

Group code by feature (vertical slices), not by type. Each feature contains all its layers.

```
Application/Features/Orders/
  Commands/
    CreateOrder/
      CreateOrderCommand.cs
      CreateOrderCommandHandler.cs
      CreateOrderCommandValidator.cs
    UpdateOrderStatus/
      UpdateOrderStatusCommand.cs
      UpdateOrderStatusCommandHandler.cs
      UpdateOrderStatusCommandValidator.cs
  Queries/
    GetOrderById/
      GetOrderByIdQuery.cs
      GetOrderByIdQueryHandler.cs
    GetOrderList/
      GetOrderListQuery.cs
      GetOrderListQueryHandler.cs
```

---

## 6. No Business Logic in Controllers

Controllers do exactly three things:
1. Map HTTP input to a MediatR command/query
2. Dispatch via `ISender.Send()`
3. Map the Result to an HTTP response

```csharp
// Correct — thin controller
[HttpPost]
public async Task<IActionResult> Create([FromBody] CreateOrderRequest request, CancellationToken ct)
{
    var command = new CreateOrderCommand(request.CustomerId, request.Items);
    var result = await _sender.Send(command, ct);
    return result.IsSuccess
        ? CreatedAtAction(nameof(GetById), new { id = result.Value }, result.Value)
        : BadRequest(result.Error);
}
```

---

## 7. FluentValidation for All Input Validation

Never validate input inside handlers. All validation goes in a `AbstractValidator<T>` class and runs via the `ValidationBehaviour` pipeline.

```csharp
public class CreateOrderCommandValidator : AbstractValidator<CreateOrderCommand>
{
    public CreateOrderCommandValidator()
    {
        RuleFor(x => x.CustomerId).NotEmpty();
        RuleFor(x => x.Items).NotEmpty().WithMessage("Order must have at least one item.");
        RuleForEach(x => x.Items).SetValidator(new OrderItemValidator());
    }
}
```

---

## 8. Unit of Work Pattern

Use a `IUnitOfWork` interface for committing transactions. Commands call `SaveChangesAsync` via `IUnitOfWork`, not via the DbContext directly (so the DbContext is not leaked to the Application layer).

```csharp
public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

---

## 9. Domain Events

Use domain events for side effects that should happen after a command succeeds (email, notifications, audit log).

```csharp
// Raise in entity
public void Confirm()
{
    if (Status != OrderStatus.Draft)
        throw new DomainException("Order already confirmed.");
    Status = OrderStatus.Confirmed;
    AddDomainEvent(new OrderConfirmedEvent(Id, CustomerId));
}

// Dispatch after SaveChanges in IUnitOfWork
public async Task<int> SaveChangesAsync(CancellationToken ct)
{
    var events = ChangeTracker.Entries<BaseEntity>()
        .SelectMany(e => e.Entity.DomainEvents)
        .ToList();

    var result = await _context.SaveChangesAsync(ct);

    foreach (var @event in events)
        await _mediator.Publish(@event, ct);

    return result;
}
```

---

## 10. Global Exception Handling

Use a global exception handler middleware — never try/catch in every controller.

```csharp
// Program.cs
app.UseExceptionHandler(builder =>
    builder.Run(async context =>
    {
        var exceptionFeature = context.Features.Get<IExceptionHandlerFeature>();
        var exception = exceptionFeature?.Error;

        context.Response.StatusCode = exception switch
        {
            ValidationException => StatusCodes.Status400BadRequest,
            NotFoundException => StatusCodes.Status404NotFound,
            _ => StatusCodes.Status500InternalServerError,
        };

        await context.Response.WriteAsJsonAsync(new {
            Error = exception?.Message ?? "An unexpected error occurred."
        });
    }));
```
