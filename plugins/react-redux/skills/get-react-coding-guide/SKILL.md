---
name: get-react-coding-guide
description: "Provides React + Redux Toolkit coding guidelines covering component design, hooks, state management, TypeScript, and performance. Use when writing, reviewing, or explaining React/Redux code. Trigger when user asks 'how should I write this component', 'what's the best practice for Redux', 'how do I structure this', or is about to implement any React/Redux feature."
---

# React + Redux Coding Guide

This skill provides coding guidelines for React and Redux Toolkit development, covering component design, hooks, state management, TypeScript, and performance patterns.

## Workflow

### Step 1: Determine the target area

Identify which concern the user is working on:

| Area | When to apply |
|---|---|
| **Component design** | Writing or reviewing React components |
| **Hooks** | Custom hooks, built-in hook usage |
| **Redux / State** | Redux slices, selectors, thunks, RTK Query |
| **TypeScript** | Typing props, state, events, generics |
| **Performance** | Memoization, code-splitting, virtualization |
| **File structure** | How to organize files and folders |
| **Security** | XSS prevention, auth tokens, CSP, open redirects, file uploads |

### Step 2: Load relevant guidelines

Always read [references/general-guidelines.md](references/general-guidelines.md) first — these apply everywhere.

Then load the specific reference for the area:
- Component design → [references/component-patterns.md](references/component-patterns.md)
- Hooks → [references/hooks-patterns.md](references/hooks-patterns.md)
- Redux / State → [references/redux-patterns.md](references/redux-patterns.md)
- Performance → [references/performance-guidelines.md](references/performance-guidelines.md)
- TypeScript → [references/typescript-guidelines.md](references/typescript-guidelines.md)
- Security → [references/security-guidelines.md](references/security-guidelines.md)

### Step 3: Apply and explain

1. Surface only the rules relevant to the user's current task — do not dump everything
2. Show concrete code examples that follow the guidelines
3. Explain *why* a pattern is preferred, not just *what* it is
4. When you see guideline violations in existing code, flag them and show the corrected version

### Step 4: Checklist before writing any React/Redux code

- [ ] Component is a function (no class components)
- [ ] All props are TypeScript-typed via an `interface`
- [ ] Local UI state uses `useState`; shared/server state uses Redux or RTK Query
- [ ] No `any` types — use `unknown` and narrow where needed
- [ ] Async operations go through `createAsyncThunk` or RTK Query, never directly in components
- [ ] Selectors are memoized with `createSelector` if they derive data
- [ ] Event handlers wrapped in `useCallback` only when passed as props to memoized children
- [ ] `key` props are stable unique IDs, never array indices for dynamic lists
- [ ] Loading and error states are handled in every async operation
- [ ] No direct state mutations outside of RTK slice reducers
