---
name: generate-react-component
description: "Generates React + Redux Toolkit code scaffolds: functional components, custom hooks, Redux slices, async thunks, and RTK Query API slices. Use when the user asks to create a component, hook, Redux slice, or any React/Redux feature. Trigger when user says 'create a component', 'add a Redux slice', 'generate a hook', 'scaffold a feature', or asks to implement any UI feature."
---

# Generate React Component

This skill generates production-ready React and Redux Toolkit code following best practices. It gathers requirements, applies the correct patterns, and produces typed TypeScript code ready to use.

## Workflow

### Step 1: Identify what to generate

Ask the user which output they need (if not already clear):

| Output | When to use |
|---|---|
| **Functional Component** | Any UI piece — page, layout, widget, form |
| **Custom Hook** | Reusable stateful/side-effect logic |
| **Redux Slice** | State management for a feature domain |
| **Async Thunk** | Async operation dispatched from a component or slice |
| **RTK Query API slice** | Data fetching and caching via RTK Query |
| **Feature scaffold** | Full feature: component + slice + hook + types |
| **Docker support** | Dockerfile, nginx.conf, .dockerignore, docker-compose.yml |

### Step 2: Gather requirements

Ask only what is missing — do not ask for things you can infer.

**For a Component:**
- Component name and purpose
- Props it receives (with types if known)
- Whether it connects to Redux state
- Whether it calls an async API
- Layout/UI behavior (list, form, modal, page, etc.)

**For a Redux Slice:**
- Feature/domain name (e.g. `auth`, `products`, `cart`)
- State shape (what data is stored)
- Async operations needed (which API calls)
- Any derived selectors needed

**For a Custom Hook:**
- What the hook encapsulates (API call, form state, timer, etc.)
- Parameters it takes
- What it returns

### Step 3: Load the relevant guidelines

Before generating, always read:
- [references/templates/](references/templates/) — pick the matching template

Also invoke [get-react-coding-guide](../get-react-coding-guide/SKILL.md) mentally and apply the checklist before outputting.

### Step 4: Generate the scaffold

Use the appropriate template from [references/templates/](references/templates/). Fill in all placeholders with real values. Output:

1. **The generated code** — fully filled in, not a template with placeholders
2. **File path** — where to create the file
3. **Import statements** — what to import and from where
4. **Integration steps** — how to wire it into the app (register slice, add to store, etc.)

### Step 5: Checklist before outputting

**If generating Docker support:**
- [ ] Base images use Alpine (`node:20-alpine`, `nginx:alpine`) — not full Debian
- [ ] Multi-stage build separates `builder` and `runner` stages
- [ ] `.dockerignore` excludes `node_modules`, `dist`, `.env*`
- [ ] nginx.conf includes SPA fallback (`try_files $uri /index.html`)
- [ ] `.gitattributes` has `* text=auto eol=lf` (prevents CRLF issues in container)

**For all component/code generation:**
- [ ] Component is a named function export (not default anonymous export)
- [ ] Props interface is defined and typed
- [ ] No `any` types used
- [ ] Async effects are in `useEffect` with proper cleanup or in RTK Query hooks
- [ ] `createAsyncThunk` used for async Redux operations (not manual `dispatch` of fetch)
- [ ] Slice uses `builder.addCase` pattern for async thunk cases
- [ ] Selectors use `createSelector` for derived data
- [ ] `useCallback`/`useMemo` used only where genuinely needed (passed to memoized child or heavy computation)
- [ ] Loading and error state modeled in slice if async
- [ ] `key` props are unique stable IDs

## Reference Templates

| I need to generate... | Use template |
|---|---|
| Functional component (pure presentational) | [references/templates/functional-component.md](references/templates/functional-component.md) |
| Functional component (connected to Redux) | [references/templates/connected-component.md](references/templates/connected-component.md) |
| Custom hook | [references/templates/custom-hook.md](references/templates/custom-hook.md) |
| Redux slice with async thunks | [references/templates/redux-slice.md](references/templates/redux-slice.md) |
| RTK Query API slice | [references/templates/rtk-query-slice.md](references/templates/rtk-query-slice.md) |
| Full feature scaffold | [references/templates/feature-scaffold.md](references/templates/feature-scaffold.md) |
| Docker support (Dockerfile + nginx + compose) | [references/templates/docker.md](references/templates/docker.md) |

## File Placement Convention

```
src/
  features/
    [featureName]/
      components/
        [ComponentName]/
          [ComponentName].tsx          ← Component
          [ComponentName].test.tsx     ← Tests
          index.ts                     ← Re-export
      hooks/
        use[HookName].ts              ← Custom hook
      store/
        [featureName]Slice.ts         ← Redux slice
        [featureName]Selectors.ts     ← Selectors (if separate)
        [featureName]Api.ts           ← RTK Query API slice
      types/
        [featureName].types.ts        ← TypeScript types/interfaces
      index.ts                        ← Public API of the feature
  store/
    store.ts                          ← Redux store setup
    rootReducer.ts                    ← Root reducer
```

## Naming Conventions

| Artifact | Convention | Example |
|---|---|---|
| Component | PascalCase | `ProductCard`, `UserProfilePage` |
| Custom hook | camelCase prefixed with `use` | `useProductList`, `useAuth` |
| Redux slice | camelCase + `Slice` suffix | `productsSlice`, `authSlice` |
| Slice state type | PascalCase + `State` suffix | `ProductsState`, `AuthState` |
| Async thunk | camelCase verb | `fetchProducts`, `createOrder` |
| Selector | camelCase prefixed with `select` | `selectProducts`, `selectAuthUser` |
| RTK Query hook | auto-generated: `use[EndpointName]Query/Mutation` | `useGetProductsQuery` |
