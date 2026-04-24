# Backend Security Guidelines (.NET Core)

Security must be built into every layer. The backend is the last and only trustworthy enforcement point — it must assume all input is malicious and all callers are untrusted.

---

## 1. Authentication — JWT Bearer Setup

```csharp
// Program.cs — JWT Bearer authentication
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],

            ValidateAudience = true,
            ValidAudience = builder.Configuration["Jwt:Audience"],

            ValidateLifetime = true,               // reject expired tokens
            ClockSkew = TimeSpan.FromSeconds(30),  // minimal clock skew tolerance

            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Secret"]!)),

            RequireExpirationTime = true,
            RequireSignedTokens = true,
        };
    });

app.UseAuthentication(); // must come before UseAuthorization
app.UseAuthorization();
```

---

## 2. Authorization — Policy-Based and Resource-Based

### Policy-based authorization

```csharp
// Define policies
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("RequireAdminRole", policy =>
        policy.RequireRole("Admin"));

    options.AddPolicy("RequireActiveAccount", policy =>
        policy.RequireClaim("account_status", "active"));

    options.AddPolicy("MinimumAge18", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));

    // Fallback — all authenticated by default
    options.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
});

// Apply on controller or action
[Authorize(Policy = "RequireAdminRole")]
[HttpDelete("{id:guid}")]
public async Task<IActionResult> Delete(Guid id, CancellationToken ct) { ... }
```

### Resource-based authorization (IDOR prevention)

IDOR (Insecure Direct Object Reference) happens when a user accesses a resource by ID without ownership checks.

```csharp
// Wrong — any authenticated user can access any order by ID
[HttpGet("{id:guid}")]
public async Task<IActionResult> GetOrder(Guid id, CancellationToken ct)
{
    var order = await _sender.Send(new GetOrderByIdQuery(id), ct);
    return order.IsSuccess ? Ok(order.Value) : NotFound();
}

// Correct — always check the resource belongs to the caller
[HttpGet("{id:guid}")]
public async Task<IActionResult> GetOrder(Guid id, CancellationToken ct)
{
    var currentUserId = Guid.Parse(User.FindFirstValue(ClaimTypes.NameIdentifier)!);
    var result = await _sender.Send(new GetOrderByIdQuery(id, currentUserId), ct);

    // Handler verifies: WHERE o.Id = @id AND o.CustomerId = @currentUserId
    return result.IsSuccess ? Ok(result.Value) : NotFound(); // 404, not 403 — don't confirm existence
}
```

### IAuthorizationService for complex rules

```csharp
public class UpdateOrderCommandHandler(IAuthorizationService authorizationService, IHttpContextAccessor httpContextAccessor)
    : IRequestHandler<UpdateOrderCommand, Result>
{
    public async Task<Result> Handle(UpdateOrderCommand request, CancellationToken ct)
    {
        var order = await _repository.GetByIdAsync(request.OrderId, ct);
        if (order is null) return Result.Failure("Order not found.");

        var authResult = await authorizationService.AuthorizeAsync(
            httpContextAccessor.HttpContext!.User, order, "CanEditOrder");

        if (!authResult.Succeeded)
            return Result.Failure("Forbidden.");

        // proceed
    }
}
```

---

## 3. Secret Management — Never in Source Control

```json
// Wrong — appsettings.json committed to git
{
  "ConnectionStrings": { "Default": "Server=prod;Password=secret123" },
  "Jwt": { "Secret": "my-super-secret-key" },
  "Stripe": { "SecretKey": "sk_live_abc123" }
}
```

```bash
# Development — .NET User Secrets (stored outside the project directory)
dotnet user-secrets init
dotnet user-secrets set "Jwt:Secret" "dev-only-secret"
dotnet user-secrets set "ConnectionStrings:Default" "Server=localhost;..."
```

```csharp
// Production — Azure Key Vault
builder.Configuration.AddAzureKeyVault(
    new Uri(builder.Configuration["KeyVault:Uri"]!),
    new DefaultAzureCredential()); // managed identity — no credentials needed

// Production — environment variables (container / CI)
// Set via deployment pipeline, not in code
```

```csharp
// Validate required secrets at startup — fail fast rather than runtime error
var jwtSecret = builder.Configuration["Jwt:Secret"]
    ?? throw new InvalidOperationException("Jwt:Secret is not configured.");
```

---

## 4. SQL Injection Prevention

EF Core parameterizes LINQ queries automatically. Risks appear only with raw SQL.

```csharp
// Wrong — string interpolation in raw SQL = SQL injection
var name = request.Name; // user input
var products = await _context.Products
    .FromSqlRaw($"SELECT * FROM Products WHERE Name = '{name}'") // injectable
    .ToListAsync(ct);

// Wrong — ExecuteSqlRaw with interpolation
await _context.Database.ExecuteSqlRawAsync(
    $"DELETE FROM Sessions WHERE UserId = '{userId}'"); // injectable

// Correct — parameterized raw SQL
var products = await _context.Products
    .FromSqlInterpolated($"SELECT * FROM Products WHERE Name = {name}") // safe
    .ToListAsync(ct);

// Correct — named parameters
await _context.Database.ExecuteSqlRawAsync(
    "DELETE FROM Sessions WHERE UserId = @userId",
    new SqlParameter("@userId", userId));

// Best — use LINQ (no raw SQL risk)
var products = await _context.Products
    .Where(p => p.Name == name)
    .ToListAsync(ct);
```

---

## 5. Security Headers

```csharp
// Program.cs — security headers middleware
app.Use(async (context, next) =>
{
    context.Response.Headers.Append("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Append("X-Frame-Options", "DENY");
    context.Response.Headers.Append("Referrer-Policy", "strict-origin-when-cross-origin");
    context.Response.Headers.Append("Permissions-Policy", "camera=(), microphone=(), geolocation=()");
    context.Response.Headers.Append(
        "Content-Security-Policy",
        "default-src 'self'; frame-ancestors 'none'; form-action 'self';");
    context.Response.Headers.Remove("Server");       // hide server info
    context.Response.Headers.Remove("X-Powered-By"); // hide tech stack
    await next();
});

// HTTPS and HSTS
app.UseHttpsRedirection();
app.UseHsts(); // adds Strict-Transport-Security header in production
```

```csharp
// appsettings.json — HSTS configuration
"Hsts": {
  "MaxAge": 31536000,      // 1 year
  "IncludeSubDomains": true,
  "Preload": true
}

// Program.cs
builder.Services.AddHsts(options =>
{
    options.MaxAge = TimeSpan.FromDays(365);
    options.IncludeSubDomains = true;
    options.Preload = true;
});
```

---

## 6. CORS — Explicit Allowlist

```csharp
// Wrong — wildcard allows any origin to call your API with credentials
builder.Services.AddCors(options =>
    options.AddDefaultPolicy(policy =>
        policy.AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod()));

// Correct — explicit allowed origins
builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
        policy
            .WithOrigins(
                builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>()!)
            .WithMethods("GET", "POST", "PUT", "PATCH", "DELETE")
            .WithHeaders("Content-Type", "Authorization", "X-CSRF-Token")
            .AllowCredentials()); // only if using cookies
});

app.UseCors("FrontendPolicy"); // before UseAuthentication
```

```json
// appsettings.Production.json
{
  "Cors": {
    "AllowedOrigins": ["https://app.yourcompany.com"]
  }
}
```

---

## 7. Rate Limiting (ASP.NET Core 7+)

```csharp
builder.Services.AddRateLimiter(options =>
{
    // Global fixed-window rate limit
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.User?.Identity?.Name ?? context.Connection.RemoteIpAddress?.ToString() ?? "anonymous",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1),
                QueueProcessingOrder = QueueProcessingOrder.OldestFirst,
                QueueLimit = 0,
            }));

    // Stricter policy for auth endpoints (brute-force protection)
    options.AddFixedWindowLimiter("auth", limiterOptions =>
    {
        limiterOptions.PermitLimit = 5;
        limiterOptions.Window = TimeSpan.FromMinutes(15);
        limiterOptions.QueueLimit = 0;
    });

    options.OnRejected = async (context, ct) =>
    {
        context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        context.HttpContext.Response.Headers.RetryAfter = "60";
        await context.HttpContext.Response.WriteAsync("Too many requests.", ct);
    };
});

app.UseRateLimiter();

// Apply strict policy to login endpoint
[HttpPost("login")]
[EnableRateLimiting("auth")]
public async Task<IActionResult> Login([FromBody] LoginCommand command, CancellationToken ct) { ... }
```

---

## 8. Password Hashing

```csharp
// Wrong — plaintext, MD5, SHA1, or unsalted SHA256
var hash = MD5.HashData(Encoding.UTF8.GetBytes(password)); // never

// Wrong — using JWT secret to hash passwords
// Wrong — BCrypt without cost factor tuning

// Correct — ASP.NET Core Identity PasswordHasher (PBKDF2 with 100k iterations)
var hasher = new PasswordHasher<ApplicationUser>();
var hash = hasher.HashPassword(user, plainTextPassword);
var result = hasher.VerifyHashedPassword(user, hash, plainTextPassword);

// Correct — BCrypt (external library: BCrypt.Net-Next)
var hash = BCrypt.Net.BCrypt.EnhancedHashPassword(password, workFactor: 12);
var isValid = BCrypt.Net.BCrypt.EnhancedVerify(password, hash);
```

---

## 9. Data Protection API (Encrypting Sensitive Data at Rest)

```csharp
// Register
builder.Services.AddDataProtection()
    .PersistKeysToAzureBlobStorage(...)  // or file system, Redis, etc.
    .ProtectKeysWithAzureKeyVault(...);

// Inject and use
public class TokenService(IDataProtectionProvider dataProtectionProvider)
{
    private readonly IDataProtector _protector =
        dataProtectionProvider.CreateProtector("TokenService.EmailVerification");

    public string Protect(string token) => _protector.Protect(token);

    public string Unprotect(string protectedToken)
    {
        try { return _protector.Unprotect(protectedToken); }
        catch (CryptographicException) { throw new InvalidTokenException(); }
    }
}
```

---

## 10. CSRF Protection

```csharp
// For APIs using cookies + SameSite (recommended for SPAs)
builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-CSRF-Token"; // frontend reads cookie, sends in header
    options.Cookie.SameSite = SameSiteMode.Strict;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.HttpOnly = false; // JavaScript must read this cookie
});

// For MVC forms — apply globally
builder.Services.AddControllersWithViews(options =>
    options.Filters.Add(new AutoValidateAntiforgeryTokenAttribute()));

// Endpoint to fetch CSRF token for SPAs
[HttpGet("csrf-token")]
[AllowAnonymous]
public IActionResult GetCsrfToken()
{
    var tokens = _antiforgery.GetAndStoreTokens(HttpContext);
    return Ok(new { token = tokens.RequestToken });
}
```

---

## 11. Sensitive Data in Logs — Redaction

```csharp
// Wrong — logging PII and credentials
logger.LogInformation("User login: email={Email}, password={Password}", email, password);
logger.LogInformation("Processing payment: card={CardNumber}", cardNumber);

// Correct — redact sensitive fields
logger.LogInformation("User login attempt: userId={UserId}", userId); // only non-sensitive ID
logger.LogInformation("Payment processed: orderId={OrderId}, last4={Last4}", orderId, last4);

// Structured logging with Serilog destructuring policies
Log.Logger = new LoggerConfiguration()
    .Destructure.ByTransforming<LoginCommand>(cmd => new { cmd.Email }) // omit Password
    .CreateLogger();
```

---

## 12. Prevent Information Disclosure

```csharp
// Wrong — expose exception details in production
app.UseDeveloperExceptionPage(); // only in Development

// Wrong — generic exception middleware leaks stack trace
app.UseExceptionHandler(builder => builder.Run(async ctx =>
{
    var ex = ctx.Features.Get<IExceptionHandlerFeature>()?.Error;
    await ctx.Response.WriteAsJsonAsync(new { Error = ex?.ToString() }); // leaks stack trace
}));

// Correct — generic message in production, details in Development only
if (app.Environment.IsDevelopment())
    app.UseDeveloperExceptionPage();
else
    app.UseExceptionHandler(errorApp => errorApp.Run(async context =>
    {
        context.Response.StatusCode = 500;
        await context.Response.WriteAsJsonAsync(new { Error = "An unexpected error occurred." });
        // Log the actual exception internally, never expose it
    }));

// Correct — no sensitive data in URLs (appears in server logs, browser history, Referer headers)
// Wrong: GET /users?ssn=123-45-6789
// Correct: POST /users/verify with body { ssn: "..." }
```

---

## 13. Mass Assignment Prevention

Never bind HTTP request bodies directly to domain entities.

```csharp
// Wrong — user can set IsAdmin = true by sending { "isAdmin": true } in the request body
[HttpPost]
public async Task<IActionResult> CreateUser([FromBody] User user) // binding to domain entity
{
    await _repository.AddAsync(user);
}

// Correct — use a DTO/Command with only the fields the user is allowed to set
public record CreateUserCommand(string Email, string FirstName, string LastName);
// Handler creates the User entity and sets IsAdmin = false explicitly
```

---

## 14. SSRF (Server-Side Request Forgery) Prevention

```csharp
// Wrong — fetching a URL from user input
[HttpPost("fetch")]
public async Task<IActionResult> FetchUrl([FromBody] string url)
{
    var response = await _httpClient.GetAsync(url); // attacker sends http://169.254.169.254/metadata
    return Ok(await response.Content.ReadAsStringAsync());
}

// Correct — validate URL against an allowlist before making any outbound HTTP call
private static readonly string[] AllowedHosts = ["api.trusted.com", "files.trusted.com"];

private static Uri ValidateAndParseUrl(string url)
{
    if (!Uri.TryCreate(url, UriKind.Absolute, out var uri))
        throw new ValidationException("Invalid URL.");

    if (uri.Scheme is not ("https" or "http"))
        throw new ValidationException("Only HTTP(S) URLs are allowed.");

    if (!AllowedHosts.Contains(uri.Host, StringComparer.OrdinalIgnoreCase))
        throw new ValidationException($"Host '{uri.Host}' is not allowed.");

    return uri;
}
```

---

## 15. Dependency Vulnerability Scanning

```bash
# List packages with known vulnerabilities — run in CI
dotnet list package --vulnerable

# Audit NuGet packages
dotnet list package --vulnerable --include-transitive

# Fail CI if critical vulnerabilities found
dotnet list package --vulnerable --include-transitive | grep -i "critical" && exit 1 || exit 0
```

Add to CI pipeline and enable Dependabot in `.github/dependabot.yml`:
```yaml
updates:
  - package-ecosystem: "nuget"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

---

## 16. Cookie Security

```csharp
builder.Services.ConfigureApplicationCookie(options =>
{
    options.Cookie.HttpOnly = true;                        // no JS access
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // HTTPS only
    options.Cookie.SameSite = SameSiteMode.Strict;         // no cross-site sending
    options.Cookie.Name = "__Host-app-session";            // __Host- prefix enforces secure + path=/
    options.ExpireTimeSpan = TimeSpan.FromHours(1);
    options.SlidingExpiration = true;
});
```

---

## OWASP Top 10 — Backend Mapping

| OWASP | .NET Core control |
|---|---|
| A01 Broken Access Control | Resource-based auth (§2); `[Authorize]` on all endpoints; IDOR checks |
| A02 Cryptographic Failures | HSTS (§5); HttpOnly cookies (§16); Data Protection API (§9); BCrypt (§8) |
| A03 Injection | EF Core LINQ (§4); `FromSqlInterpolated` for raw SQL |
| A04 Insecure Design | Clean Architecture; Result pattern; input validation on all commands |
| A05 Security Misconfiguration | Security headers (§5); CORS allowlist (§6); no dev middleware in prod |
| A06 Vulnerable Components | `dotnet list package --vulnerable` (§15); Dependabot |
| A07 Auth Failures | JWT validation (§1); rate limiting on auth (§7); password hashing (§8) |
| A08 Software Integrity | Signed NuGet packages; lock files; trusted registries |
| A09 Logging Failures | Redact PII (§11); structured audit logging; never log credentials |
| A10 SSRF | URL allowlist validation before any outbound HTTP call (§14) |
