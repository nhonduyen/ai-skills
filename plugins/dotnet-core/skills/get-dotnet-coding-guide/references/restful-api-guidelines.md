# RESTful API Guidelines (.NET Core)

RESTful APIs treat every thing the system manages as a **resource** with a stable URL. HTTP methods express the operation, URL expresses the target, and status codes express the outcome.

---

## 1. Resource Naming

Resources are nouns, not verbs. URLs identify things, HTTP methods describe what to do to them.

```
# Wrong — verb in URL
GET  /api/getProducts
POST /api/createProduct
POST /api/deleteProduct/{id}

# Correct — noun resource, method expresses action
GET    /api/products
POST   /api/products
DELETE /api/products/{id}
```

**Rules:**
- Use **plural nouns**: `/products`, `/orders`, `/customers`
- Use **kebab-case** for multi-word resources: `/product-categories`, `/order-items`
- Use **lowercase** throughout: `/api/products` not `/api/Products`
- Keep URLs **stable** — never encode a verb, state, or operation name in the path

---

## 2. HTTP Methods — Semantics

| Method | Semantics | Idempotent | Body |
|---|---|---|---|
| `GET` | Read resource(s) — never changes state | Yes | None |
| `POST` | Create new resource or trigger action | No | Request body |
| `PUT` | Full replacement of an existing resource | Yes | Request body (complete) |
| `PATCH` | Partial update of an existing resource | No | Fields to change |
| `DELETE` | Remove a resource | Yes | None |

```csharp
// GET — read a collection
[HttpGet]
public async Task<IActionResult> GetList([FromQuery] GetProductListQuery query, CancellationToken ct)

// GET — read a single resource
[HttpGet("{id:guid}")]
public async Task<IActionResult> GetById(Guid id, CancellationToken ct)

// POST — create
[HttpPost]
public async Task<IActionResult> Create([FromBody] CreateProductCommand command, CancellationToken ct)

// PUT — full replace (client sends all fields)
[HttpPut("{id:guid}")]
public async Task<IActionResult> Replace(Guid id, [FromBody] ReplaceProductCommand command, CancellationToken ct)

// PATCH — partial update (client sends only changed fields)
[HttpPatch("{id:guid}")]
public async Task<IActionResult> Update(Guid id, [FromBody] PatchProductRequest request, CancellationToken ct)

// DELETE — remove
[HttpDelete("{id:guid}")]
public async Task<IActionResult> Delete(Guid id, CancellationToken ct)
```

---

## 3. HTTP Status Codes

Return the most specific status code for each outcome.

| Situation | Status Code |
|---|---|
| GET / PATCH / PUT successful | `200 OK` |
| POST created new resource | `201 Created` + `Location` header |
| DELETE / PUT / PATCH with no body to return | `204 No Content` |
| Async operation accepted, not yet complete | `202 Accepted` + polling URL |
| Client input invalid (validation failure) | `400 Bad Request` |
| Unauthenticated | `401 Unauthorized` |
| Authenticated but forbidden | `403 Forbidden` |
| Resource not found | `404 Not Found` |
| Method not allowed on resource | `405 Method Not Allowed` |
| Conflict (duplicate, stale update) | `409 Conflict` |
| Unprocessable entity (semantic error) | `422 Unprocessable Entity` |
| Rate limit exceeded | `429 Too Many Requests` |
| Server fault | `500 Internal Server Error` |

```csharp
// POST — return 201 with Location header pointing to the new resource
[HttpPost]
public async Task<IActionResult> Create([FromBody] CreateProductCommand command, CancellationToken ct)
{
    var result = await _sender.Send(command, ct);
    return result.IsSuccess
        ? CreatedAtAction(nameof(GetById), new { id = result.Value }, result.Value)
        : BadRequest(result.Error);
}

// DELETE — return 204, no body
[HttpDelete("{id:guid}")]
public async Task<IActionResult> Delete(Guid id, CancellationToken ct)
{
    var result = await _sender.Send(new DeleteProductCommand(id), ct);
    return result.IsSuccess ? NoContent() : NotFound(result.Error);
}
```

---

## 4. URL Hierarchy for Sub-Resources

Model ownership relationships as nested paths, but only one level deep.

```
# Parent → child relationship
GET  /api/orders/{orderId}/items          # list items of an order
GET  /api/orders/{orderId}/items/{itemId} # single item in an order
POST /api/orders/{orderId}/items          # add item to an order

# Wrong — too deeply nested (fragile URLs)
GET /api/customers/{id}/orders/{orderId}/items/{itemId}/returns
```

If nesting goes beyond one level, expose the child as a top-level resource with a filter:
```
# Better — child resource with filter
GET /api/order-items?orderId={orderId}
```

---

## 5. Filtering, Sorting, and Pagination — Query Parameters

Never encode filter/sort/page state in the URL path.

```csharp
// Correct — all query parameters
[HttpGet]
public async Task<IActionResult> GetList(
    [FromQuery] string? search,
    [FromQuery] string? category,
    [FromQuery] string? sortBy,          // "name", "price", "createdAt"
    [FromQuery] string? sortDirection,   // "asc" | "desc"
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 20,
    CancellationToken ct = default)
```

**Pagination envelope** — always return metadata alongside the data:

```json
{
  "items": [ ... ],
  "totalCount": 142,
  "page": 1,
  "pageSize": 20,
  "totalPages": 8
}
```

```csharp
// C# record for paginated response
public record PaginatedList<T>(
    IReadOnlyList<T> Items,
    int TotalCount,
    int Page,
    int PageSize)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasNextPage => Page < TotalPages;
    public bool HasPreviousPage => Page > 1;
}
```

---

## 6. Consistent Error Response — ProblemDetails (RFC 7807)

All error responses use `ProblemDetails` format — never return a raw string or custom error shape.

```csharp
// Program.cs — enable ProblemDetails for all errors
builder.Services.AddProblemDetails();

// Or customise the problem details factory:
builder.Services.AddProblemDetails(options =>
    options.CustomizeProblemDetails = ctx =>
    {
        ctx.ProblemDetails.Extensions["traceId"] =
            Activity.Current?.Id ?? ctx.HttpContext.TraceIdentifier;
    });
```

```json
// 400 Bad Request — validation failure
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Validation failed",
  "status": 400,
  "traceId": "00-abc...",
  "errors": {
    "Name": ["Name is required."],
    "Price": ["Price must be greater than 0."]
  }
}

// 404 Not Found
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
  "title": "Product not found",
  "status": 404,
  "traceId": "00-abc..."
}
```

Map known result errors to status codes in global exception middleware:

```csharp
app.UseExceptionHandler(builder => builder.Run(async context =>
{
    var exceptionFeature = context.Features.Get<IExceptionHandlerFeature>();
    var ex = exceptionFeature?.Error;

    (int statusCode, string title) = ex switch
    {
        ValidationException  => (400, "Validation failed"),
        NotFoundException    => (404, "Resource not found"),
        ConflictException    => (409, "Conflict"),
        ForbiddenException   => (403, "Forbidden"),
        _                    => (500, "An unexpected error occurred"),
    };

    context.Response.StatusCode = statusCode;
    await context.Response.WriteAsJsonAsync(new ProblemDetails
    {
        Status = statusCode,
        Title = title,
        Extensions = { ["traceId"] = Activity.Current?.Id ?? context.TraceIdentifier },
    });
}));
```

---

## 7. API Versioning

Version the API when you need to ship breaking changes without breaking existing consumers.

```csharp
// NuGet: Asp.Versioning.Mvc + Asp.Versioning.Mvc.ApiExplorer
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),          // /api/v1/products
        new HeaderApiVersionReader("api-version")  // api-version: 1.0 header
    );
});
```

```csharp
// Controller opt-in to version
[ApiController]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/products")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [MapToApiVersion("1.0")]
    public IActionResult GetV1() { ... }

    [HttpGet]
    [MapToApiVersion("2.0")]
    public IActionResult GetV2() { ... }
}
```

**Versioning strategy:**
- Prefer **URL segment versioning** (`/api/v1/`) — explicit and cache-friendly
- Keep v1 alive when shipping v2 — deprecate with `Deprecated = true`, send `Sunset` header
- Never introduce breaking changes in the same version

---

## 8. HATEOAS — Links in Responses (Optional but Recommended)

Return hypermedia links so clients can discover valid next operations without hardcoding URLs.

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Widget Pro",
  "status": "active",
  "_links": {
    "self":   { "href": "/api/v1/products/3fa85...", "method": "GET" },
    "update": { "href": "/api/v1/products/3fa85...", "method": "PUT" },
    "delete": { "href": "/api/v1/products/3fa85...", "method": "DELETE" }
  }
}
```

---

## 9. Idempotency Keys for Non-Idempotent Operations

POST is not idempotent by default. Allow clients to supply an `Idempotency-Key` header so retries are safe.

```csharp
// Middleware or filter: if key seen before, return cached response
[HttpPost]
public async Task<IActionResult> Create(
    [FromBody] CreateOrderCommand command,
    [FromHeader(Name = "Idempotency-Key")] string? idempotencyKey,
    CancellationToken ct)
{
    if (idempotencyKey != null)
    {
        var cached = await _idempotencyStore.GetAsync(idempotencyKey, ct);
        if (cached != null) return Ok(cached); // replay stored response
    }

    var result = await _sender.Send(command, ct);
    if (result.IsSuccess && idempotencyKey != null)
        await _idempotencyStore.SetAsync(idempotencyKey, result.Value, ct);

    return result.IsSuccess
        ? CreatedAtAction(nameof(GetById), new { id = result.Value }, result.Value)
        : BadRequest(result.Error);
}
```

---

## 10. Long-Running Operations — 202 Accepted

When an operation takes more than ~1 second, return `202 Accepted` immediately and give the client a URL to poll for status.

```csharp
[HttpPost("reports")]
[ProducesResponseType(StatusCodes.Status202Accepted)]
public async Task<IActionResult> GenerateReport([FromBody] GenerateReportCommand command, CancellationToken ct)
{
    var jobId = await _sender.Send(command, ct);
    return AcceptedAtAction(
        nameof(GetReportStatus),
        new { jobId },
        new { jobId, statusUrl = Url.Action(nameof(GetReportStatus), new { jobId }) });
}

[HttpGet("reports/{jobId:guid}/status")]
public async Task<IActionResult> GetReportStatus(Guid jobId, CancellationToken ct)
{
    var status = await _sender.Send(new GetReportStatusQuery(jobId), ct);
    return status.IsCompleted
        ? Ok(status)      // 200 with result URL
        : Accepted(status); // still running — 202 again
}
```

---

## 11. Content Negotiation

```csharp
// Support JSON (default) and problem+json for errors
builder.Services.AddControllers(options =>
{
    options.RespectBrowserAcceptHeader = true;
    options.ReturnHttpNotAcceptable = true; // 406 if unsupported Accept header
})
.AddJsonOptions(options =>
{
    options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
    options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
});
```

---

## 12. OpenAPI / Swagger Documentation

Every endpoint must be documented with summary, response types, and parameter descriptions.

```csharp
// NuGet: Swashbuckle.AspNetCore
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo { Title = "My API", Version = "v1" });
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT",
    });
    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        [new OpenApiSecurityScheme { Reference = new OpenApiReference { Type = ReferenceType.SecurityScheme, Id = "Bearer" } }] = []
    });

    // Include XML comments from controller and DTO projects
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    options.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, xmlFile));
});

// Annotate controller actions
/// <summary>Returns a paginated list of products.</summary>
/// <param name="page">1-based page number</param>
/// <param name="pageSize">Max 100</param>
[HttpGet]
[ProducesResponseType(typeof(PaginatedList<ProductListItemDto>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status401Unauthorized)]
public async Task<IActionResult> GetList(...)
```

---

## Quick Reference: URL Design Cheat Sheet

```
Collection:         GET    /api/v1/products
Create:             POST   /api/v1/products
Single resource:    GET    /api/v1/products/{id}
Full replace:       PUT    /api/v1/products/{id}
Partial update:     PATCH  /api/v1/products/{id}
Delete:             DELETE /api/v1/products/{id}

Sub-resource list:  GET    /api/v1/orders/{id}/items
Sub-resource:       GET    /api/v1/orders/{id}/items/{itemId}

Filtered list:      GET    /api/v1/products?category=electronics&page=2&pageSize=20
Sorted list:        GET    /api/v1/products?sortBy=price&sortDirection=desc

Non-CRUD action:    POST   /api/v1/orders/{id}/cancel    (acceptable for state transitions)
Bulk action:        POST   /api/v1/products/bulk-delete  (POST with body listing IDs)
```
