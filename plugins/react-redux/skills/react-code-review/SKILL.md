---
name: react-code-review
description: "Reviews React + Redux code against best practices: component design, hooks usage, Redux patterns, TypeScript correctness, and performance. Use when the user asks to review, check, or critique their React/Redux code. Trigger when user says 'review this component', 'check my Redux slice', 'what's wrong with this hook', 'review my PR', or 'audit this feature'."
---

# React + Redux Code Review

This skill reviews React and Redux Toolkit code against best practices, identifying anti-patterns, performance issues, type safety problems, and Redux misuse. It produces a structured, actionable report.

## Workflow

### Step 1: Identify the scope

Determine what to review:
- A single file (component, hook, slice)
- A diff between two branches
- A full feature directory

If reviewing a git diff:
```bash
git diff <base-branch>...<head-branch> -- '*.ts' '*.tsx'
```

### Step 2: Load the checklists

Read [references/checklist.md](references/checklist.md) — all review criteria are there, organized by category.

Also read [../get-react-coding-guide/references/general-guidelines.md](../get-react-coding-guide/references/general-guidelines.md) for underlying rules.

### Step 3: Review by category

For each changed file, review against all applicable checklist categories:

1. **Component Design** — structure, responsibility, props
2. **Hooks** — correctness of dependency arrays, rules of hooks, custom hooks
3. **Redux / State** — slice design, selector memoization, thunk patterns
4. **TypeScript** — type safety, no `any`, proper inference
5. **Performance** — unnecessary re-renders, missing memoization, large bundles
6. **Accessibility** — semantic HTML, ARIA, keyboard navigation
7. **Testing** — coverage of critical paths (if test files are in scope)

Focus only on **changed lines** (`+` in the diff). Do not flag pre-existing issues unless they directly interact with the changed code.

### Step 4: Produce the report

```
## React Code Review: `<scope>`

### Summary
<1-2 sentences: what changed, overall impression>

### Files Reviewed
- [x] [src/features/products/components/ProductCard.tsx](...)
- [x] [src/features/products/store/productsSlice.ts](...)
- ...

### Findings

#### Critical — <Short title>
- **File**: [ProductCard.tsx:42](ProductCard.tsx#L42)
- **Category**: <which checklist category>
- **Issue**: <what's wrong and why it matters>
- **Fix**:
  ```tsx
  // corrected code
  ```

#### Warning — <Short title>
...

#### Suggestion — <Short title>
...

### Checklist Summary
| Category | Result |
|---|---|
| Component Design | Pass |
| Hooks | 1 warning |
| Redux / State | Pass |
| TypeScript | 1 issue |
| Performance | Pass |
| Accessibility | 1 suggestion |

### Verdict
<Approve / Approve with suggestions / Request changes>
```

### Severity levels

| Level | Meaning |
|---|---|
| **Critical** | Will cause bugs, data loss, security issue, or accessibility failure |
| **Warning** | Performance problem, anti-pattern that will hurt maintainability, or type safety bypass |
| **Suggestion** | Style improvement, better idiom, optional refactor |

### Important behaviors

- **Every finding must include a file and line number** — `[file.tsx:42](file.tsx#L42)`. No line number = no finding.
- Be actionable: every finding needs a concrete fix (code snippet when helpful)
- Don't nitpick things that are clearly fine — focus on real issues
- If the code is clean, say so explicitly
- Group related findings in the same file together
