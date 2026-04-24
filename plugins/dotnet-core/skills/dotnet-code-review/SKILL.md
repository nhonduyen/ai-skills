---
name: dotnet-code-review
description: "Reviews .NET Core code against SOLID principles, Clean Architecture, EF Core performance, RESTful API design, security, and C# best practices. Use when the user asks to review, check, or critique their .NET Core code. Trigger when user says 'review this handler', 'check my EF query', 'review my controller', 'does this follow SOLID', 'is this RESTful', 'what's wrong with this code', 'review my PR', or 'audit this feature'."
---

# .NET Core Code Review

This skill reviews .NET Core code against SOLID principles, Clean Architecture rules, EF Core performance patterns, RESTful API design, security, and modern C# best practices. It produces a structured, actionable report.

## Workflow

### Step 1: Identify the scope

Determine what to review:
- A single file (entity, handler, repository, controller)
- A diff between two branches
- A full feature directory

If reviewing a git diff:
```bash
git diff <base-branch>...<head-branch> -- '*.cs'
```

### Step 2: Load the checklists

Read [references/checklist.md](references/checklist.md) — all review criteria organized by category.

Also read:
- [../get-dotnet-coding-guide/references/efcore-guidelines.md](../get-dotnet-coding-guide/references/efcore-guidelines.md) for any Infrastructure/EF code
- [../get-dotnet-coding-guide/references/clean-architecture.md](../get-dotnet-coding-guide/references/clean-architecture.md) for layer dependency rules

### Step 3: Classify files by layer

Match each changed file to a Clean Architecture layer:
- `Domain/` → Domain rules checklist
- `Application/Features/` → Application/CQRS checklist
- `Infrastructure/` → Infrastructure/EF Core checklist
- `Api/Controllers/` → API layer checklist

### Step 4: Review each file against its layer checklist

Focus on **changed lines** only (`+` in the diff). Cite the exact line number for every finding.

### Step 5: Produce the report

```
## .NET Core Code Review: `<scope>`

### Summary
<1-2 sentences: layers affected, overall impression>

### Files Reviewed
- [x] [src/Application/Features/Products/Commands/CreateProduct/CreateProductCommandHandler.cs](...)
- [x] [src/Infrastructure/Persistence/Repositories/ProductRepository.cs](...)
- ...

### Findings

#### Critical — <Short title>
- **File**: [ProductRepository.cs:42](ProductRepository.cs#L42)
- **Category**: EF Core Performance
- **Issue**: <what's wrong and why it matters>
- **Fix**:
  ```csharp
  // corrected code
  ```

#### Warning — <Short title>
...

#### Suggestion — <Short title>
...

### Checklist Summary
| Category | Result |
|---|---|
| SOLID Principles | 1 warning |
| Clean Architecture (Layer Dependencies) | Pass |
| Domain Model | Pass |
| Application / CQRS | 1 warning |
| EF Core Performance | 2 issues |
| C# Best Practices | 1 suggestion |
| API Layer — RESTful Design | Pass |
| Security | Pass |

### Verdict
<Approve / Approve with suggestions / Request changes>
```

### Severity levels

| Level | Meaning |
|---|---|
| **Critical** | Security vulnerability, data loss risk, will cause runtime failure, or violates Clean Architecture dependency rule |
| **Warning** | Performance issue (N+1, full entity load, missing AsNoTracking), anti-pattern that hurts maintainability |
| **Suggestion** | Style improvement, better C# idiom, missed opportunity to use a built-in |

### Important behaviors

- **Every finding must include a file and line number** — `[file.cs:42](file.cs#L42)`. No line number = no finding.
- Be specific about EF Core issues — name the exact query and what it loads unnecessarily
- If the code is clean, say so explicitly — don't invent problems
- Group related findings in the same file together
