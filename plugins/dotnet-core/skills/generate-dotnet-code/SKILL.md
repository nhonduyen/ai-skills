---
name: generate-dotnet-code
description: "Generates .NET Core code scaffolds following Clean Architecture: domain entities, application commands/queries/handlers, validators, repositories, EF Core configurations, and API controllers. Use when the user asks to create any backend feature. Trigger when user says 'create a command', 'add a query', 'generate an entity', 'scaffold a feature', 'create a controller', or asks to implement any backend operation."
---

# Generate .NET Core Code

This skill generates production-ready .NET Core code following Clean Architecture, EF Core performance best practices, and modern C# patterns.

## Workflow

### Step 1: Identify what to generate

Ask the user which output(s) they need:

| Output | When to use |
|---|---|
| **Domain Entity** | New business entity with domain rules |
| **Command + Handler** | Write operation (create, update, delete) |
| **Query + Handler** | Read operation (get by ID, list, search) |
| **Validator** | FluentValidation for a command or query |
| **Repository** | Data access abstraction |
| **EF Core Configuration** | Entity type configuration |
| **API Controller** | Thin HTTP endpoint |
| **Full Feature Scaffold** | All of the above for one domain object |
| **Docker support** | Dockerfile, .dockerignore, docker-compose.yml with SQL Server |

### Step 2: Gather requirements

Ask only what is missing — do not ask for things you can infer.

**For a Command:**
- Domain name (e.g., `Product`, `Order`, `Invoice`)
- Operation (Create / Update / Delete / custom action)
- Input data (what the caller sends)
- Business rules to enforce
- What the handler persists

**For a Query:**
- Domain name
- Query type (GetById / GetList / Search / paginated)
- Filter criteria
- Which fields to return (projection)

**For an Entity:**
- Entity name and fields
- Relationships (one-to-many, many-to-many)
- Business invariants (rules the entity must enforce)

### Step 3: Load the relevant guidelines

Before generating, always check:
- [references/templates/](references/templates/) — pick the matching template
- [../get-dotnet-coding-guide/references/efcore-guidelines.md](../get-dotnet-coding-guide/references/efcore-guidelines.md) for any query involving EF Core
- [../get-dotnet-coding-guide/references/clean-architecture.md](../get-dotnet-coding-guide/references/clean-architecture.md) for layer placement rules

### Step 4: Generate the scaffold

Use the matching template and fill in all placeholders with real values. Output:

1. **The generated code** — complete, no placeholder text
2. **File paths** — exact path per Clean Architecture layer
3. **Registration steps** — DI wiring, MediatR registration if needed
4. **Any follow-up steps** — add to DbContext, create migration, etc.

### Step 5: Checklist before outputting

**If generating Docker support:**
- [ ] SDK image uses `mcr.microsoft.com/dotnet/sdk:8.0-alpine` for build stage
- [ ] Runtime image uses `mcr.microsoft.com/dotnet/aspnet:8.0-alpine` — not full Debian
- [ ] Project files are copied before source for layer-cache optimisation
- [ ] App runs as a non-root user (`adduser`/`USER appuser`)
- [ ] `.dockerignore` excludes `**/bin`, `**/obj`, `.env*`
- [ ] Secrets passed via environment variables — never baked into image
- [ ] `.gitattributes` has `* text=auto eol=lf` (prevents CRLF issues in container)

**For all code generation:**
- [ ] Domain entity has no EF Core / infrastructure dependencies
- [ ] Command/Query is a plain record or class (no logic)
- [ ] Handler is in Application layer and depends only on interfaces
- [ ] `CancellationToken` passed to all async operations
- [ ] Read queries use `AsNoTracking()` and `.Select()` for projection
- [ ] Write commands use tracked entities (no `AsNoTracking` for writes)
- [ ] Validation is in a FluentValidation `AbstractValidator<TCommand>`
- [ ] Error cases return a `Result<T>` or discriminated union — not exceptions
- [ ] Controller maps HTTP status correctly (201 Created, 204 No Content, 404, etc.)
- [ ] No business logic in the controller

## Reference Templates

| I need to generate... | Use template |
|---|---|
| Domain entity | [references/templates/domain-entity.md](references/templates/domain-entity.md) |
| Create command + handler + validator | [references/templates/command-handler.md](references/templates/command-handler.md) |
| Query + handler (by ID or list) | [references/templates/query-handler.md](references/templates/query-handler.md) |
| Repository interface + implementation | [references/templates/repository.md](references/templates/repository.md) |
| Thin API controller | [references/templates/api-controller.md](references/templates/api-controller.md) |
| EF Core entity configuration | [references/templates/efcore-configuration.md](references/templates/efcore-configuration.md) |
| Docker support (Dockerfile + compose + SQL Server) | [references/templates/docker.md](references/templates/docker.md) |

## File Placement (Clean Architecture)

```
src/
  [ProjectName].Domain/
    Entities/
      [EntityName].cs
    Interfaces/
      I[EntityName]Repository.cs
    Enums/
      [EnumName].cs

  [ProjectName].Application/
    Features/
      [EntityName]s/
        Commands/
          Create[EntityName]/
            Create[EntityName]Command.cs
            Create[EntityName]CommandHandler.cs
            Create[EntityName]CommandValidator.cs
        Queries/
          Get[EntityName]ById/
            Get[EntityName]ByIdQuery.cs
            Get[EntityName]ByIdQueryHandler.cs
          Get[EntityName]List/
            Get[EntityName]ListQuery.cs
            Get[EntityName]ListQueryHandler.cs
    Common/
      Models/
        Result.cs
        PaginatedList.cs
      Behaviours/
        ValidationBehaviour.cs
        LoggingBehaviour.cs

  [ProjectName].Infrastructure/
    Persistence/
      ApplicationDbContext.cs
      Configurations/
        [EntityName]Configuration.cs
      Repositories/
        [EntityName]Repository.cs
    Migrations/

  [ProjectName].Api/
    Controllers/
      [EntityName]sController.cs
    Program.cs
```
