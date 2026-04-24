# .NET Core Code Review Checklist

---

## SOLID Principles

### Single Responsibility Principle (SRP)

- [ ] Each class has exactly one reason to change — no class does more than one thing
- [ ] Handlers contain only orchestration logic — no validation, no email, no logging (those go in pipeline behaviors or event handlers)
- [ ] Repositories handle data access only — no business logic inside repositories
- [ ] Controllers handle only HTTP mapping and dispatch — no business operations
- [ ] No god classes: classes that own data access + business logic + notification + formatting in one place

### Open/Closed Principle (OCP)

- [ ] New behavior is added by adding new classes — not by adding `if/else` branches to existing ones
- [ ] Conditional dispatch on a type/string (e.g., `if type == "email"`) replaced with polymorphism (interface + multiple implementations registered in DI)
- [ ] MediatR pipeline behaviors used for cross-cutting concerns (logging, validation, caching) instead of modifying handlers
- [ ] Switch statements that must grow with every new variant replaced with strategy or visitor pattern

### Liskov Substitution Principle (LSP)

- [ ] No overridden method throws `NotSupportedException` or `NotImplementedException` — if a derived class can't honor the contract, the hierarchy is wrong
- [ ] Derived entity classes honor all invariants and postconditions of the base class `Submit()` / `Cancel()` / domain methods
- [ ] Read-only repositories do not implement write interfaces (segregate them instead — see ISP)
- [ ] No covariant return type violations or hidden overrides that silently drop behavior

### Interface Segregation Principle (ISP)

- [ ] Interfaces are small and focused — no interface has methods that some implementors throw on
- [ ] Repository interfaces separated into read and write sides where consumers only need one (`IOrderReader` / `IOrderWriter`)
- [ ] Service interfaces split by client need — not one `IOrderService` with 15 methods consumed partially by each caller
- [ ] No "marker interface" abuse — interfaces carry behavioral contracts, not just type tagging (use attributes for tagging)

### Dependency Inversion Principle (DIP)

- [ ] Application layer handlers depend on interfaces (`IOrderRepository`, `IUnitOfWork`, `IEmailSender`) — never on concrete Infrastructure classes (`ApplicationDbContext`, `OrderRepository`)
- [ ] No `new ConcreteService()` inside a class — all dependencies injected via constructor
- [ ] No `ServiceLocator` / `IServiceProvider.GetService()` inside business code
- [ ] All external services (email, storage, HTTP clients) abstracted behind an interface defined in Application or Domain, implemented in Infrastructure
- [ ] DI registrations live in Infrastructure / Presentation `DependencyInjection.cs` extension methods — not scattered across the codebase

---

## Clean Architecture — Layer Dependencies

- [ ] Domain layer has no external dependencies (no EF Core, no MediatR, no ASP.NET attributes)
- [ ] Application layer depends only on Domain interfaces (not Infrastructure implementations)
- [ ] Application layer does not reference `Microsoft.EntityFrameworkCore` except via `IApplicationDbContext`
- [ ] Infrastructure layer is not referenced by Domain or Application projects
- [ ] Controllers are in the Presentation/API layer — not in Application or Domain

## Domain Model

- [ ] Entities use private setters — state changes only through domain methods
- [ ] Entity constructor is private/protected — creation goes through static factory method
- [ ] Domain logic (invariants, business rules) lives in the Entity, not in handlers
- [ ] Value objects are immutable records with structural equality
- [ ] Domain exceptions (`DomainException`) used for invariant violations — not `ArgumentException`
- [ ] Collections exposed as `IReadOnlyList<T>`, backed by a private `List<T>` field
- [ ] No EF Core data annotations on Domain entities (no `[Key]`, `[Required]`, `[MaxLength]`)

## Application Layer — CQRS

- [ ] Commands and queries are plain records with no logic
- [ ] One handler class per command or query (not one handler for multiple operations)
- [ ] Handlers do not contain validation logic — validation is in `AbstractValidator<T>`
- [ ] Read-only queries use `IApplicationDbContext` directly (not repository) for projection control
- [ ] Write commands use repository for domain object retrieval
- [ ] Result pattern used for expected failures — not exceptions
- [ ] `CancellationToken` parameter present and passed through to every async call
- [ ] Domain entities never returned from query handlers — always a flat DTO projection

## EF Core Performance

- [ ] All read-only queries use `AsNoTracking()`
- [ ] All queries use `.Select()` for server-side projection — no loading full entities then mapping
- [ ] No lazy loading configured (no `virtual` navigation + `UseLazyLoadingProxies`)
- [ ] N+1 queries eliminated — related data loaded with `Include()` or via projection (not loops)
- [ ] Multiple `Include()` on collections use `AsSplitQuery()` to avoid Cartesian explosion
- [ ] Pagination uses server-side `.Skip().Take()` — not in-memory after `ToList()`
- [ ] Bulk updates/deletes use `ExecuteUpdateAsync` / `ExecuteDeleteAsync` (EF Core 7+), not load-loop-save
- [ ] Frequently queried columns have database indexes in `IEntityTypeConfiguration`
- [ ] `CancellationToken` passed to all EF Core async methods (`ToListAsync`, `FirstOrDefaultAsync`, etc.)
- [ ] Entity configurations use `IEntityTypeConfiguration<T>` — not fluent config inside `OnModelCreating` directly
- [ ] Value objects mapped with `OwnsOne` — not separate tables unless needed

## C# Best Practices

- [ ] `record` used for DTOs and value objects
- [ ] Nullable reference types enabled and respected — no `!` without certainty, no `?` suppression
- [ ] No `.Result` or `.Wait()` on async calls (deadlock risk)
- [ ] No `async void` (except event handlers)
- [ ] Guard clauses at the top of methods — happy path flat, not deeply nested
- [ ] Switch expressions used where exhaustive pattern matching applies
- [ ] `IReadOnlyList<T>` returned from methods, not `IEnumerable<T>` (prevents deferred execution surprises)
- [ ] `nameof()` used for property name references — no magic strings
- [ ] No `catch (Exception ex) { throw ex; }` — use `throw;` to preserve stack trace
- [ ] File-scoped namespaces used (C# 10+)
- [ ] Primary constructors used where appropriate (C# 12)

## API Layer — RESTful Design

### Resource & URL Design

- [ ] URL uses **plural nouns**, not verbs: `/api/v1/products` not `/api/v1/getProducts`
- [ ] URL is **lowercase kebab-case**: `/product-categories` not `/ProductCategories`
- [ ] No action verbs embedded in the path — HTTP method conveys the action (`DELETE /products/{id}` not `POST /products/delete/{id}`)
- [ ] Sub-resources nested at most one level: `/orders/{id}/items`, not `/customers/{cid}/orders/{oid}/items/{iid}`
- [ ] Filtering, sorting, and search use **query parameters** — not path segments
- [ ] API is versioned via URL segment: `/api/v1/`, `/api/v2/` — breaking changes go in a new version

### HTTP Methods & Idempotency

- [ ] `GET` never mutates state
- [ ] `POST` used for creation or non-idempotent actions only
- [ ] `PUT` performs a **full replacement** — client sends all fields, not just changed ones
- [ ] `PATCH` performs a **partial update** — only changed fields in the body
- [ ] `DELETE` is idempotent — a second `DELETE` on an already-deleted resource returns `404`, not `500`

### HTTP Status Codes

- [ ] `POST` that creates a resource returns `201 Created` with a `Location` header pointing to the new resource
- [ ] `PUT`, `PATCH`, `DELETE` with no response body return `204 No Content`
- [ ] Long-running operations return `202 Accepted` with a status-polling URL — not a blocking `200`
- [ ] Authentication failure returns `401 Unauthorized`, authorization failure returns `403 Forbidden`
- [ ] Duplicate / stale-update conflicts return `409 Conflict`
- [ ] Validation errors return `400 Bad Request` (syntactic) or `422 Unprocessable Entity` (semantic)
- [ ] No `200 OK` with an error payload — status code must reflect the outcome

### Error Response Format

- [ ] All error responses use `ProblemDetails` format (RFC 7807) — no raw strings, no custom error envelopes
- [ ] `ProblemDetails` includes a `traceId` / `correlationId` extension for debugging
- [ ] Validation errors include an `errors` field with per-field messages
- [ ] No stack traces, internal type names, or file paths in error responses

### Pagination & Collections

- [ ] Paginated responses return an envelope: `{ items, totalCount, page, pageSize, totalPages }`
- [ ] Pagination is server-side (`.Skip().Take()`) — never `ToList()` then slice in memory
- [ ] Collection endpoints support at least `page` and `pageSize` query parameters
- [ ] `pageSize` is capped at a maximum (e.g., 100) — unbounded requests rejected

### Controller Hygiene

- [ ] Controllers are thin — no business logic, no domain operations
- [ ] `ISender` used (not `IMediator`) to dispatch commands and queries
- [ ] `CancellationToken` received from action parameter and passed through to `_sender.Send()`
- [ ] `ProducesResponseType` attributes present for all response shapes (for OpenAPI)
- [ ] Route constraints used for typed parameters (`{id:guid}`, `{page:int}`)
- [ ] No `try/catch` in controllers — global exception middleware handles it
- [ ] `CreatedAtAction(nameof(GetById), ...)` used on POST — not a hardcoded URL string

### OpenAPI / Swagger

- [ ] Every endpoint has an XML `<summary>` comment describing what it does
- [ ] All `ProducesResponseType` annotations are present, including error status codes
- [ ] Bearer security scheme defined in Swagger setup and applied to secured endpoints
- [ ] Enum values render as strings (`JsonStringEnumConverter`) in the Swagger UI

## Security

### Authentication & Authorization

- [ ] JWT Bearer configured with `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`, `ValidateIssuerSigningKey`, and `ClockSkew = TimeSpan.Zero`
- [ ] All non-public endpoints have `[Authorize]` or are covered by a global authorization filter
- [ ] Policy-based authorization used for role/claim checks — no manual `if (user.Role == "Admin")` in handlers
- [ ] **IDOR prevention**: resource-based authorization checks that the requesting user owns the resource (compare `resource.UserId == currentUserId`) before returning or mutating it
- [ ] Multi-tenant queries always filter by `TenantId` — no cross-tenant data leakage possible
- [ ] Auth endpoints (login, register, password reset) are rate-limited (`FixedWindowLimiter` or similar) with a `429` response on breach
- [ ] GUID IDs used for resource identifiers — sequential integers allow enumeration attacks

### Secret Management

- [ ] No secrets (connection strings, API keys, JWT signing keys) hardcoded in `appsettings.json` or source code
- [ ] Secrets loaded from environment variables, `dotnet user-secrets` (dev), or Azure Key Vault (prod)
- [ ] `DefaultAzureCredential` (managed identity) used for Azure resources — no client secrets in app config

### SQL Injection

- [ ] Raw SQL never uses string concatenation with user input — `FromSqlRaw($"...{userInput}")` is absent
- [ ] Raw SQL uses `FromSqlInterpolated` (safe interpolation) or explicitly parameterized `FromSqlRaw` with `SqlParameter` objects
- [ ] All query filtering done through LINQ — EF Core translates to parameterized SQL automatically

### Security Headers & Transport

- [ ] HTTPS enforced in production via `UseHttpsRedirection()` and `UseHsts()`
- [ ] Security headers middleware sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, and `Content-Security-Policy`
- [ ] CORS configured with an explicit allowlist of origins — `AllowAnyOrigin()` not used in production
- [ ] `SameSite=Strict`, `HttpOnly`, and `Secure` flags on authentication cookies

### Password & Sensitive Data

- [ ] Passwords hashed with `PasswordHasher<TUser>` (ASP.NET Identity) or BCrypt — never stored as plain text, MD5, or SHA1/SHA256 without salt
- [ ] Data Protection API (`IDataProtector`) used for encrypting sensitive values at rest (not custom encryption)
- [ ] PII and credentials never logged — `ILogger` calls redact or omit user passwords, tokens, SSNs

### Request Safety

- [ ] CSRF/AntiForgery token validated on state-mutating endpoints (POST/PUT/DELETE) when using cookie authentication
- [ ] Mass assignment prevented — HTTP request bodies bound to DTOs/request records, never directly to domain entities
- [ ] User-supplied URLs validated against an allowlist of allowed hosts before making outbound HTTP requests (SSRF prevention)
- [ ] File upload endpoints validate MIME type and file size server-side — not trusting client-supplied `Content-Type`

### Information Disclosure

- [ ] `UseDeveloperExceptionPage()` only active in Development — not in staging or production
- [ ] API error responses return a generic message and a correlation ID — no stack traces, type names, or internal paths
- [ ] No stack traces or internal exception messages returned in `ProblemDetails` in non-development environments
- [ ] Logging does not include full request bodies that may contain passwords or tokens

### Dependency Security

- [ ] `dotnet list package --vulnerable` run in CI — build fails on known vulnerabilities
- [ ] Dependabot or Renovate configured to auto-open PRs for security patches
- [ ] No packages with abandoned maintainers or known CVEs without a mitigation plan

## Validation

- [ ] `AbstractValidator<T>` classes exist for every command and query with user input
- [ ] `ValidationBehaviour<TRequest, TResponse>` pipeline behavior registered and active
- [ ] Validation rules cover: required fields, max lengths, value ranges, format validation
- [ ] Cross-field validation uses `.Must()` or custom rule sets
- [ ] Async validators used for DB-backed uniqueness checks (`MustAsync`)
