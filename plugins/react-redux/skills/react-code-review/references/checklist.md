# React + Redux Code Review Checklist

---

## Component Design

- [ ] Component is a function (no class components)
- [ ] Each component has a single, clear responsibility — no god components
- [ ] Component is named with PascalCase and matches the file name
- [ ] Named export used (not anonymous default export)
- [ ] Props are typed with a `Props` interface (not inline type or `any`)
- [ ] Optional props have sensible defaults via destructuring defaults
- [ ] No props drilling more than 2 levels — use context or Redux instead
- [ ] `displayName` set on `React.memo` or `forwardRef` components

## Hooks

- [ ] Rules of Hooks followed: no hooks inside conditionals, loops, or nested functions
- [ ] `useEffect` dependency arrays are complete and accurate (no missing deps, no unnecessary deps)
- [ ] `useEffect` cleanup function present for subscriptions, timers, and AbortControllers
- [ ] `useCallback` only used when the handler is passed to a memoized child component
- [ ] `useMemo` only used for genuinely expensive computations or reference stability
- [ ] No `useEffect` used to sync Redux state into local state (read Redux directly)
- [ ] Custom hooks extract one concern and are named `use[Something]`

## Redux / State

- [ ] `useAppSelector` and `useAppDispatch` used (not raw `useSelector`/`useDispatch`)
- [ ] Selectors are named starting with `select`
- [ ] Derived selectors use `createSelector` for memoization
- [ ] No inline selector functions in `useAppSelector` (they lose memoization)
- [ ] Slices use `createAsyncThunk` for async operations, not manual `fetch` in components
- [ ] Async thunk uses `rejectWithValue` for error handling
- [ ] Slice `extraReducers` uses `builder.addCase` (not deprecated object syntax)
- [ ] Non-serializable values (class instances, functions, Dates) not stored in Redux
- [ ] RTK Query used for server data instead of manual thunks where appropriate
- [ ] Cache tag invalidation logic is correct in RTK Query endpoints

## TypeScript

- [ ] No `any` types — `unknown` used and narrowed where type is not certain
- [ ] All component props interfaces are typed
- [ ] Event handler types are explicit (`React.ChangeEvent<HTMLInputElement>`, etc.)
- [ ] No unsafe type assertions (`as SomeType`) without a preceding type guard
- [ ] No non-null assertions (`!`) without certainty the value cannot be null
- [ ] Generic components type their generic parameter (not infer to `unknown`)
- [ ] Return type of `createAsyncThunk` typed correctly (return type, arg type, thunk API)

## Performance

- [ ] `key` props use stable unique IDs — not array index for dynamic lists
- [ ] Large lists (50+ items) use virtualization (`@tanstack/react-virtual` or `react-window`)
- [ ] Routes and heavy components are lazy-loaded with `React.lazy` + `Suspense`
- [ ] No new object or array literals created in JSX that would cause child re-renders
- [ ] `React.memo` applied to components that render many times with stable props (not everywhere)
- [ ] Images have explicit `width` and `height` to prevent layout shift
- [ ] Images below the fold use `loading="lazy"`

## Accessibility

- [ ] Buttons have descriptive `aria-label` if their text content is not self-explanatory (icon buttons)
- [ ] Form inputs are associated with labels (`htmlFor` / `aria-label`)
- [ ] Interactive elements are keyboard-navigable (focusable, Enter/Space work)
- [ ] Dynamic content updates announced with `aria-live` where appropriate
- [ ] Images have meaningful `alt` text (empty string `alt=""` for decorative images)
- [ ] Color is not the only indicator of meaning (icons, text, patterns supplement)
- [ ] Modal dialogs trap focus and close on Escape

## Loading & Error Handling

- [ ] Every async operation handles loading state (spinner, disabled button, skeleton)
- [ ] Every async operation handles error state (error message, retry option)
- [ ] Empty state handled gracefully (not just `undefined` rendering nothing)
- [ ] Error boundaries wrap feature-level components to contain crashes

## Security

- [ ] `dangerouslySetInnerHTML` is never used with unsanitized content — DOMPurify applied before rendering any HTML string
- [ ] Auth tokens (JWT, session tokens) are not stored in `localStorage` or `sessionStorage` — backend sets HttpOnly cookies
- [ ] URLs used in `href` or `src` are validated against an allowlist of safe protocols (`https:`, `http:`, `mailto:`) before rendering
- [ ] All `<a target="_blank">` links include `rel="noopener noreferrer"`
- [ ] Redirect targets from query params or user input are validated against a relative-path allowlist before calling `navigate()`
- [ ] `eval()`, `new Function()`, or `setTimeout(string)` are never called with user-controlled input
- [ ] `VITE_` / `REACT_APP_` env vars hold only public identifiers — no API secrets, DB passwords, or private keys
- [ ] File upload inputs restrict MIME type and file size both in the `accept` attribute and in the `onChange` handler
- [ ] Redux state is wiped on logout — `authSlice` returns `initialState` and root reducer resets on logout action
- [ ] CSRF token included on mutating requests (POST/PUT/PATCH/DELETE) when using cookie-based auth
- [ ] No AI-generated or server-supplied HTML rendered raw — sanitize or render as plain text
- [ ] `npm audit --audit-level=high` is part of CI and passes with no high/critical vulnerabilities
- [ ] CDN scripts and styles loaded with `integrity` and `crossorigin="anonymous"` (Subresource Integrity)

## Testing (when test files are in scope)

- [ ] Critical rendering paths have tests
- [ ] Redux slice reducers have unit tests for each case
- [ ] Custom hooks tested with `renderHook`
- [ ] Component tests use `@testing-library/react` — no Enzyme
- [ ] Tests do not assert on implementation details (no `find(MyChildComponent)`)
- [ ] Async tests use `waitFor` or `findBy*` queries correctly
