# C# Best Practices for .NET Core

## 0. SOLID Principles

SOLID is the foundation for every design decision. Apply all five principles at every layer.

---

### S — Single Responsibility Principle

**A class has one reason to change.** Each class does exactly one thing.

In Clean Architecture this maps directly to layers:
- **Entity** → encapsulates domain invariants only
- **Handler** → orchestrates one use case only
- **Repository** → data access for one aggregate only
- **Controller** → HTTP mapping for one resource only

```csharp
// Wrong — handler doing validation + business logic + email sending
public class CreateOrderCommandHandler : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        // Validation — not this class's responsibility
        if (string.IsNullOrWhiteSpace(request.CustomerId.ToString()))
            return Result.Failure<Guid>("Customer ID is required.");

        var order = Order.Create(request.CustomerId);
        await _repository.AddAsync(order, ct);
        await _unitOfWork.SaveChangesAsync(ct);

        // Sending email — not this class's responsibility either
        await _emailService.SendOrderConfirmationAsync(order.Id, ct);

        return Result.Success(order.Id);
    }
}

// Correct — handler does one thing: orchestrate the use case
// Validation → ValidationBehaviour (pipeline)
// Email → domain event handler (OrderConfirmedEventHandler)
public class CreateOrderCommandHandler : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    private readonly IOrderRepository _repository;
    private readonly IUnitOfWork _unitOfWork;

    public CreateOrderCommandHandler(IOrderRepository repository, IUnitOfWork unitOfWork)
    {
        _repository = repository;
        _unitOfWork = unitOfWork;
    }

    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var order = Order.Create(request.CustomerId);
        await _repository.AddAsync(order, ct);
        await _unitOfWork.SaveChangesAsync(ct); // domain events dispatched here
        return Result.Success(order.Id);
    }
}
```

---

### O — Open/Closed Principle

**Open for extension, closed for modification.** Add new behavior by adding new code, not changing existing code.

In practice: use interfaces, abstract classes, and MediatR pipeline behaviors. Extend behavior by adding new implementations or behaviors — never by editing existing classes.

```csharp
// Wrong — adding new notification type requires modifying this class
public class NotificationService
{
    public async Task SendAsync(string type, string message)
    {
        if (type == "email") await SendEmailAsync(message);
        else if (type == "sms") await SendSmsAsync(message);
        // Every new channel requires editing this method
        else if (type == "push") await SendPushAsync(message);
    }
}

// Correct — closed to modification, open to extension via new implementations
public interface INotificationChannel
{
    string ChannelType { get; }
    Task SendAsync(string message, CancellationToken ct);
}

public class EmailNotificationChannel : INotificationChannel
{
    public string ChannelType => "email";
    public Task SendAsync(string message, CancellationToken ct) => /* send email */;
}

public class SmsNotificationChannel : INotificationChannel
{
    public string ChannelType => "sms";
    public Task SendAsync(string message, CancellationToken ct) => /* send SMS */;
}

// NotificationService never changes when a new channel is added
public class NotificationService(IEnumerable<INotificationChannel> channels)
{
    public async Task SendAsync(string channelType, string message, CancellationToken ct)
    {
        var channel = channels.FirstOrDefault(c => c.ChannelType == channelType)
            ?? throw new InvalidOperationException($"No channel registered for '{channelType}'.");
        await channel.SendAsync(message, ct);
    }
}

// OCP with MediatR pipeline behaviors: add cross-cutting concerns without touching handlers
// New logging behavior — handlers never change
public class LoggingBehaviour<TRequest, TResponse>(ILogger<TRequest> logger)
    : IPipelineBehavior<TRequest, TResponse> where TRequest : notnull
{
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        logger.LogInformation("Handling {Request}", typeof(TRequest).Name);
        var response = await next();
        logger.LogInformation("Handled {Request}", typeof(TRequest).Name);
        return response;
    }
}
```

---

### L — Liskov Substitution Principle

**Derived types must be fully substitutable for their base types.** A subclass must not weaken preconditions, strengthen postconditions, or throw where the base does not.

```csharp
// Wrong — derived class breaks the contract: throws where base does not
public abstract class Repository<T>
{
    public abstract Task<T?> GetByIdAsync(Guid id, CancellationToken ct);
    public abstract Task AddAsync(T entity, CancellationToken ct);
}

public class ReadOnlyProductRepository : Repository<Product>
{
    public override Task<Product?> GetByIdAsync(Guid id, CancellationToken ct) => /* OK */;
    public override Task AddAsync(Product entity, CancellationToken ct)
        => throw new NotSupportedException("This repository is read-only."); // LSP violation
}

// Correct — split the interface so read-only consumers never depend on AddAsync
public interface IReadRepository<T>
{
    Task<T?> GetByIdAsync(Guid id, CancellationToken ct);
}

public interface IWriteRepository<T> : IReadRepository<T>
{
    Task AddAsync(T entity, CancellationToken ct);
    Task UpdateAsync(T entity, CancellationToken ct);
    Task DeleteAsync(T entity, CancellationToken ct);
}

// Query handlers use IReadRepository — no AddAsync exposed
// Command handlers use IWriteRepository — full contract available
```

```csharp
// LSP with domain entities — derived entities must honor base invariants
public abstract class Document
{
    public Guid Id { get; protected set; }
    public DocumentStatus Status { get; protected set; }

    // Contract: only Draft documents can be submitted
    public virtual void Submit()
    {
        if (Status != DocumentStatus.Draft)
            throw new DomainException("Only draft documents can be submitted.");
        Status = DocumentStatus.Submitted;
    }
}

public class Invoice : Document
{
    // Correct — strengthens the precondition check (still compatible)
    public override void Submit()
    {
        if (TotalAmount <= 0)
            throw new DomainException("Cannot submit an invoice with zero amount.");
        base.Submit(); // honors the base contract
    }
}
```

---

### I — Interface Segregation Principle

**No client should depend on methods it does not use.** Keep interfaces small and focused.

```csharp
// Wrong — fat interface forces implementors to provide methods they don't need
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<List<Order>> GetByCustomerIdAsync(Guid customerId, CancellationToken ct);
    Task<List<Order>> GetPendingOrdersAsync(CancellationToken ct);
    Task<int> CountByStatusAsync(OrderStatus status, CancellationToken ct);
    Task AddAsync(Order order, CancellationToken ct);
    Task UpdateAsync(Order order, CancellationToken ct);
    Task DeleteAsync(Order order, CancellationToken ct);
    Task BulkInsertAsync(IEnumerable<Order> orders, CancellationToken ct); // not all repos support this
    Task<byte[]> ExportToCsvAsync(CancellationToken ct); // definitely not a repository concern
}

// Correct — segregated interfaces, each client uses only what it needs
public interface IOrderReader
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<List<Order>> GetByCustomerIdAsync(Guid customerId, CancellationToken ct);
}

public interface IOrderWriter
{
    Task AddAsync(Order order, CancellationToken ct);
    Task UpdateAsync(Order order, CancellationToken ct);
    Task DeleteAsync(Order order, CancellationToken ct);
}

public interface IOrderRepository : IOrderReader, IOrderWriter { }

// Query handler — depends only on IOrderReader, not the full write interface
public class GetOrderByIdQueryHandler(IOrderReader reader) : IRequestHandler<GetOrderByIdQuery, Result<OrderDetailDto>>
{
    ...
}
```

---

### D — Dependency Inversion Principle

**High-level modules must not depend on low-level modules. Both must depend on abstractions.** Abstractions must not depend on details — details depend on abstractions.

This is what Clean Architecture enforces architecturally. DI container wires up the actual implementations at runtime.

```csharp
// Wrong — Application handler depends directly on Infrastructure (concrete EF DbContext)
public class CreateOrderCommandHandler
{
    private readonly ApplicationDbContext _dbContext; // ← direct dependency on Infrastructure

    public CreateOrderCommandHandler(ApplicationDbContext dbContext) => _dbContext = dbContext;

    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var order = Order.Create(request.CustomerId);
        await _dbContext.Orders.AddAsync(order, ct); // coupled to EF Core
        await _dbContext.SaveChangesAsync(ct);
        return Result.Success(order.Id);
    }
}

// Correct — Application depends on abstractions defined in Domain/Application
// Infrastructure implements those abstractions; DI wires them at startup
public class CreateOrderCommandHandler(IOrderRepository repository, IUnitOfWork unitOfWork)
    : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var order = Order.Create(request.CustomerId);
        await repository.AddAsync(order, ct);   // depends on abstraction
        await unitOfWork.SaveChangesAsync(ct);  // depends on abstraction
        return Result.Success(order.Id);
    }
}

// DI registration in Infrastructure layer — details depend on abstractions
services.AddScoped<IOrderRepository, OrderRepository>();   // detail implements abstraction
services.AddScoped<IUnitOfWork, UnitOfWork>();             // detail implements abstraction
```

```csharp
// DIP with external services — always inject via interface
public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body, CancellationToken ct);
}

// SendGrid implementation — Infrastructure detail
public class SendGridEmailSender(SendGridClient client) : IEmailSender
{
    public Task SendAsync(string to, string subject, string body, CancellationToken ct) => ...;
}

// Application handler depends on IEmailSender — swappable, testable
public class OrderConfirmedEventHandler(IEmailSender emailSender)
    : INotificationHandler<OrderConfirmedEvent>
{
    public Task Handle(OrderConfirmedEvent notification, CancellationToken ct)
        => emailSender.SendAsync(..., ct);
}
```

---

## 1. Records for DTOs and Value Objects

Use `record` for immutable data transfer objects and value objects. Records give structural equality and built-in deconstruction for free.

```csharp
// DTO — use record
public record OrderDetailDto(
    Guid Id,
    string CustomerName,
    decimal TotalAmount,
    IReadOnlyList<OrderItemDto> Items
);

// Value object — use record
public record Money(decimal Amount, string Currency)
{
    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new DomainException("Currency mismatch.");
        return this with { Amount = Amount + other.Amount };
    }
}
```

---

## 2. Nullable Reference Types

Enable `#nullable enable` project-wide. Every reference type must be explicitly nullable or guaranteed non-null.

```xml
<!-- .csproj -->
<Nullable>enable</Nullable>
```

```csharp
// Non-nullable — compiler ensures this is always set
public string Name { get; private set; }

// Nullable — explicitly signals this may be absent
public string? MiddleName { get; private set; }

// Null-safe navigation
var city = customer?.Address?.City;

// Null-coalescing with assignment
_name ??= ComputeName();

// Null-coalescing for defaults
var label = name ?? "Unknown";
```

---

## 3. Pattern Matching

Use pattern matching to replace verbose type checks and null guards.

```csharp
// Type pattern
if (shape is Circle { Radius: > 0 } circle)
    return Math.PI * circle.Radius * circle.Radius;

// Switch expression
var description = order.Status switch
{
    OrderStatus.Draft => "Draft",
    OrderStatus.Confirmed => "Confirmed",
    OrderStatus.Shipped => "Shipped",
    OrderStatus.Cancelled => "Cancelled",
    _ => throw new ArgumentOutOfRangeException(nameof(order.Status)),
};

// Null check patterns
if (response is { IsSuccess: true, Data: not null } success)
    Process(success.Data);

// List patterns (C# 11+)
if (args is [var first, var second, ..])
    Console.WriteLine($"{first}, {second}");
```

---

## 4. Result Pattern for Error Handling

Never throw exceptions for expected business failures. Use a Result type.

```csharp
// Result.cs — simple Result type
public class Result
{
    protected Result(bool isSuccess, string? error)
    {
        IsSuccess = isSuccess;
        Error = error;
    }

    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public string? Error { get; }

    public static Result Success() => new(true, null);
    public static Result Failure(string error) => new(false, error);
    public static Result<T> Success<T>(T value) => new(value, true, null);
    public static Result<T> Failure<T>(string error) => new(default!, false, error);
}

public class Result<T> : Result
{
    private readonly T _value;

    protected internal Result(T value, bool isSuccess, string? error)
        : base(isSuccess, error) => _value = value;

    public T Value => IsSuccess
        ? _value
        : throw new InvalidOperationException("Cannot access Value of a failed result.");
}
```

```csharp
// Usage in handler
public async Task<Result<OrderDetailDto>> Handle(GetOrderByIdQuery request, CancellationToken ct)
{
    var order = await _context.Orders
        .AsNoTracking()
        .Where(o => o.Id == request.OrderId)
        .Select(o => new OrderDetailDto(...))
        .FirstOrDefaultAsync(ct);

    return order is null
        ? Result.Failure<OrderDetailDto>($"Order {request.OrderId} not found.")
        : Result.Success(order);
}

// Usage in controller
var result = await _sender.Send(query, ct);
return result.IsSuccess ? Ok(result.Value) : NotFound(result.Error);
```

---

## 5. Async/Await Best Practices

```csharp
// Always await — never .Result or .Wait()
// Wrong
var order = _repository.GetByIdAsync(id).Result; // deadlock risk
// Correct
var order = await _repository.GetByIdAsync(id, cancellationToken);

// No async void (except event handlers)
// Wrong
public async void HandleEvent() { ... }
// Correct
public async Task HandleEventAsync() { ... }

// ConfigureAwait(false) in libraries (not needed in ASP.NET Core — no SynchronizationContext)
// In library code only:
await Task.Delay(100).ConfigureAwait(false);

// Parallel async with Task.WhenAll
var (orders, customers) = await (
    Task.WhenAll(GetOrdersAsync(ct), GetCustomersAsync(ct))
).ContinueWith(t => (t.Result[0], t.Result[1]));

// Cleaner with ValueTuple
var ordersTask = GetOrdersAsync(ct);
var customersTask = GetCustomersAsync(ct);
await Task.WhenAll(ordersTask, customersTask);
var orders = await ordersTask;
var customers = await customersTask;
```

---

## 6. LINQ Best Practices

```csharp
// Materialize only when needed — don't call ToList() prematurely
// Wrong — materializes before filtering
var products = await _context.Products.ToListAsync();
var active = products.Where(p => p.IsActive).ToList();

// Correct — filter in DB
var active = await _context.Products
    .Where(p => p.IsActive)
    .ToListAsync(cancellationToken);

// Prefer IReadOnlyList<T> over IEnumerable<T> for returned collections
// IEnumerable could represent an un-executed query — IReadOnlyList is always materialized
public IReadOnlyList<ProductDto> Products { get; }

// Use Any() instead of Count() > 0
if (orders.Any(o => o.Status == OrderStatus.Pending)) { ... }

// Use FirstOrDefault with a predicate (single DB call)
var product = await _context.Products
    .FirstOrDefaultAsync(p => p.Id == id, cancellationToken);
```

---

## 7. Modern C# Syntax

```csharp
// Primary constructors (C# 12)
public class OrderService(IOrderRepository repository, IUnitOfWork unitOfWork)
{
    public async Task<Result<Guid>> CreateAsync(CreateOrderCommand command, CancellationToken ct)
    {
        var order = Order.Create(command.CustomerId);
        await repository.AddAsync(order, ct);
        await unitOfWork.SaveChangesAsync(ct);
        return Result.Success(order.Id);
    }
}

// Collection expressions (C# 12)
int[] numbers = [1, 2, 3, 4, 5];
List<string> names = ["Alice", "Bob"];

// Target-typed new
private readonly List<string> _errors = [];
Dictionary<string, int> counts = new();

// Global using directives (in GlobalUsings.cs)
global using System;
global using System.Collections.Generic;
global using System.Threading;
global using System.Threading.Tasks;

// File-scoped namespaces
namespace MyApp.Application.Features.Orders.Queries;

public record GetOrderByIdQuery(Guid OrderId) : IRequest<Result<OrderDetailDto>>;
```

---

## 8. Dependency Injection

```csharp
// Register by lifetime correctly:
// Singleton — one instance per application lifetime (stateless services, HttpClient factories)
services.AddSingleton<IEmailTemplateCache, EmailTemplateCache>();

// Scoped — one instance per HTTP request (DbContext, repositories, unit of work)
services.AddScoped<IApplicationDbContext, ApplicationDbContext>();
services.AddScoped<IOrderRepository, OrderRepository>();

// Transient — new instance every time (stateless lightweight services)
services.AddTransient<IEmailSender, SmtpEmailSender>();

// Register all validators in an assembly
services.AddValidatorsFromAssembly(typeof(CreateOrderCommandValidator).Assembly);

// Register MediatR + pipeline behaviours
services.AddMediatR(cfg => {
    cfg.RegisterServicesFromAssembly(typeof(CreateOrderCommandHandler).Assembly);
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehaviour<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(LoggingBehaviour<,>));
});
```

---

## 9. Guard Clauses

Use guard clauses at the top of methods to fail fast and keep the happy path flat.

```csharp
// Wrong — deeply nested
public async Task<Result<Guid>> CreateAsync(CreateOrderCommand command, CancellationToken ct)
{
    if (command != null)
    {
        if (command.CustomerId != Guid.Empty)
        {
            // actual work buried here
        }
    }
}

// Correct — guard clauses, flat happy path
public async Task<Result<Guid>> CreateAsync(CreateOrderCommand command, CancellationToken ct)
{
    ArgumentNullException.ThrowIfNull(command);
    if (command.CustomerId == Guid.Empty)
        return Result.Failure<Guid>("Customer ID is required.");

    // happy path at the top level
    var order = Order.Create(command.CustomerId);
    await _repository.AddAsync(order, ct);
    await _unitOfWork.SaveChangesAsync(ct);
    return Result.Success(order.Id);
}
```

---

## 10. Avoid These Anti-Patterns

| Anti-pattern | Correct approach |
|---|---|
| `catch (Exception ex) { throw ex; }` | `catch (Exception ex) { throw; }` — preserves stack trace |
| Swallowing exceptions silently | Log and re-throw, or convert to Result |
| `Task.Run` in ASP.NET handlers | Not needed — ASP.NET is already async |
| `.Result` / `.Wait()` on async calls | `await` all the way up |
| `static` service state | Use scoped/transient DI services |
| God classes with many responsibilities | Split into focused classes |
| Magic strings for property names | `nameof(Property)` |
| `dynamic` types | Explicit types with generics |
| Returning `null` from domain methods | Return `Result.Failure` or `Option<T>` |
