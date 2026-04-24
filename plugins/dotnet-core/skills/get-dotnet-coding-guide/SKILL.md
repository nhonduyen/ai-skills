---
name: get-dotnet-coding-guide
description: "Provides .NET Core coding guidelines covering SOLID principles, Clean Architecture layers, EF Core performance, CQRS with MediatR, and C# best practices. Use when writing, reviewing, or explaining .NET Core code. Trigger when user asks 'how should I structure this', 'what's the right EF Core pattern', 'how do I handle errors in Clean Architecture', 'does this follow SOLID', or is about to implement any .NET Core feature."
---

# .NET Core Coding Guide

This skill provides coding guidelines for .NET Core development, covering SOLID principles, Clean Architecture, EF Core performance, CQRS/MediatR, and modern C# best practices.

## Workflow

### Step 1: Determine the layer and concern

Identify which layer the user is working in:

| Layer | Examples | When to apply |
|---|---|---|
| **Domain** | Entities, Value Objects, Domain Events | Core business rules, entity design |
| **Application** | Commands, Queries, Handlers, DTOs, Validators | Use cases, orchestration, CQRS |
| **Infrastructure** | Repositories, DbContext, EF Configs, External APIs | Data access, EF Core queries |
| **Presentation / API** | Controllers, Middleware, DI Registration | HTTP, routing, request/response mapping |
| **RESTful API** | URL design, status codes, versioning, pagination | Designing or reviewing any API endpoint |
| **Security** | Auth, authorization, secrets, headers, rate limiting | Any code touching auth, data access control, or external input |

### Step 2: Load relevant guidelines

Always read [references/general-guidelines.md](references/general-guidelines.md) first.

Then load the layer-specific reference:
- Domain → [references/clean-architecture.md](references/clean-architecture.md) (Domain section)
- Application → [references/clean-architecture.md](references/clean-architecture.md) (Application section)
- Infrastructure → [references/efcore-guidelines.md](references/efcore-guidelines.md)
- All layers → [references/csharp-best-practices.md](references/csharp-best-practices.md) **(always read Section 0 — SOLID first)**
- Presentation / API + RESTful API → [references/restful-api-guidelines.md](references/restful-api-guidelines.md)
- Security → [references/security-guidelines.md](references/security-guidelines.md)

### Step 3: Apply and explain

1. Surface only the rules relevant to the user's current task
2. Show concrete C# code examples following the guidelines
3. Explain *why* a pattern is required — dependency rule, performance, testability
4. When you see anti-patterns in existing code, flag them with corrected versions

### Step 4: Checklist before writing any .NET Core code

**SOLID**
- [ ] Each class has one reason to change (SRP) — no handler doing validation + logic + notifications
- [ ] New behavior added via new class / implementation, not if/else in existing code (OCP)
- [ ] Derived types fully honor base class contracts — no `NotSupportedException` overrides (LSP)
- [ ] Interfaces are small and focused — no fat interface forcing unused method implementations (ISP)
- [ ] Application depends on abstractions, not Infrastructure concretions — no `new ConcreteService()` (DIP)

**Clean Architecture**
- [ ] Domain entities have no external dependencies (no EF Core attributes in Domain)
- [ ] Application layer depends only on Domain/Application interfaces (not Infrastructure implementations)
- [ ] Command/Query handlers do one thing only — no mixed read+write in one handler

**EF Core**
- [ ] All EF Core read-only queries use `AsNoTracking()`
- [ ] Queries select only needed columns with `.Select()` — no `ToList()` of full entities first
- [ ] `CancellationToken` passed through every async method

**Application**
- [ ] No exceptions for control flow — use Result pattern
- [ ] Validators live in Application layer using FluentValidation
- [ ] Controllers are thin — no business logic, only request mapping and dispatch

**RESTful API**
- [ ] URL uses plural nouns, no verbs in the path (`/products`, not `/getProducts`)
- [ ] HTTP method matches the operation: GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE (remove)
- [ ] POST returns `201 Created` with a `Location` header; DELETE returns `204 No Content`
- [ ] Errors returned as `ProblemDetails` (RFC 7807) — no raw strings or custom error shapes
- [ ] Pagination response includes `totalCount`, `page`, `pageSize`, and the items array
- [ ] API is versioned (`/api/v1/`) when there is any risk of breaking existing consumers

**Security**
- [ ] Auth endpoints are rate-limited — no unbounded login/register attempts
- [ ] Authorization checked at the resource level for multi-tenant or user-owned data (IDOR prevention)
- [ ] Secrets loaded from environment / Key Vault — no hardcoded connection strings or API keys
- [ ] Raw SQL uses `FromSqlInterpolated` or parameters — never string concatenation (`FromSqlRaw` + unsafe format)
- [ ] Security headers configured (HSTS, X-Content-Type-Options, X-Frame-Options, CSP)
- [ ] Passwords hashed with BCrypt or `PasswordHasher<T>` — never stored plain or MD5/SHA1
