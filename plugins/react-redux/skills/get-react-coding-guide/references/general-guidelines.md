# React + Redux General Guidelines

These guidelines apply to all React and Redux code across every feature and component.

---

## 1. Component Rules

### Always use functional components
Class components are forbidden. Every component is a function.

```tsx
// Correct
const ProductCard = ({ product }: ProductCardProps) => {
  return <div>{product.name}</div>;
};

// Wrong — class component
class ProductCard extends React.Component {}
```

### One component per file
Each component lives in its own file. The file name matches the component name (PascalCase).

### Named exports only
Use named exports for all components. Default exports make refactoring harder and IDE tooling weaker.

```tsx
// Correct
export const ProductCard = ({ product }: ProductCardProps) => { ... };

// Wrong
export default function ProductCard() { ... }
```

### Small, focused components
A component should do one thing. If a component has more than ~150 lines, extract smaller components. If it has more than 2-3 concerns (fetch data + format + render complex UI), split it.

### Props interface always typed

```tsx
interface ProductCardProps {
  product: Product;
  onAddToCart: (productId: string) => void;
  isLoading?: boolean;
}

const ProductCard = ({ product, onAddToCart, isLoading = false }: ProductCardProps) => {
  ...
};
```

---

## 2. State Management Rules

### Local UI state → `useState`
Use `useState` for state that only affects a single component: form inputs, open/closed toggles, hover state.

### Shared / server state → Redux or RTK Query
Use Redux for state shared across multiple components. Use RTK Query for server data (fetch, cache, invalidate).

### Never use `useEffect` to sync Redux state to local state
This creates double state and desync bugs. Read directly from the Redux store via a selector.

```tsx
// Wrong — double state
const [user, setUser] = useState(null);
useEffect(() => { setUser(reduxUser); }, [reduxUser]);

// Correct — single source of truth
const user = useSelector(selectCurrentUser);
```

### Never dispatch from outside components/thunks
Only dispatch from React components, event handlers, or thunks. Never dispatch from utility functions or services.

---

## 3. Hook Rules

### Follow the Rules of Hooks
- Call hooks only at the top level — never inside loops, conditions, or nested functions
- Call hooks only from React function components or custom hooks

### Dependency arrays must be complete
Every value used inside a `useEffect`, `useMemo`, or `useCallback` must be in its dependency array. Use the `eslint-plugin-react-hooks` exhaustive-deps rule.

```tsx
// Wrong — missing dependency
useEffect(() => {
  fetchProduct(productId); // productId not in deps
}, []);

// Correct
useEffect(() => {
  fetchProduct(productId);
}, [productId]);
```

### `useCallback` only when the function is a prop of a memoized child

```tsx
// Correct — handler passed to memoized child
const handleClick = useCallback(() => {
  dispatch(addToCart(product.id));
}, [dispatch, product.id]);

return <MemoizedButton onClick={handleClick} />;

// Unnecessary — not passed to memoized child
const handleClick = useCallback(() => { ... }, [...]); // remove useCallback here
```

### `useMemo` only for genuinely expensive computations

```tsx
// Correct — expensive sort/filter over large array
const sortedProducts = useMemo(
  () => [...products].sort((a, b) => a.price - b.price),
  [products]
);

// Wrong — trivial operation does not need memoization
const label = useMemo(() => `Hello ${name}`, [name]); // just write: `Hello ${name}`
```

---

## 4. TypeScript Rules

### No `any`
`any` disables all type checking. Use `unknown` and narrow with type guards.

```typescript
// Wrong
const handleResponse = (data: any) => { ... };

// Correct
const handleResponse = (data: unknown) => {
  if (isProduct(data)) { ... }
};
```

### Use `interface` for object shapes, `type` for unions/intersections

```typescript
// Object shape → interface
interface Product {
  id: string;
  name: string;
  price: number;
}

// Union → type
type Status = 'idle' | 'loading' | 'succeeded' | 'failed';
type ProductOrNull = Product | null;
```

### Type all event handlers

```tsx
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setValue(e.target.value);
};

const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};
```

### Use `as const` for constant objects and arrays

```typescript
const SORT_OPTIONS = ['price', 'name', 'rating'] as const;
type SortOption = typeof SORT_OPTIONS[number]; // 'price' | 'name' | 'rating'
```

---

## 5. Key Props Rule

### Never use array index as `key` for dynamic lists

```tsx
// Wrong — inserting/removing items breaks component identity
{items.map((item, index) => <Item key={index} item={item} />)}

// Correct — stable unique ID
{items.map(item => <Item key={item.id} item={item} />)}
```

---

## 6. Error and Loading States

Every async operation must handle three states: loading, success, and error.

```tsx
const ProductList = () => {
  const { data: products, isLoading, isError } = useGetProductsQuery();

  if (isLoading) return <Spinner />;
  if (isError) return <ErrorMessage />;

  return <ul>{products?.map(p => <ProductItem key={p.id} product={p} />)}</ul>;
};
```

---

## 7. Side Effects Rules

### All side effects go in `useEffect` or thunks
Never perform side effects (API calls, subscriptions, timers) directly in the render function.

### Clean up effects that need cleanup

```tsx
useEffect(() => {
  const subscription = subscribeToUpdates(id);
  return () => subscription.unsubscribe(); // cleanup
}, [id]);
```

---

## 8. Immutability Outside RTK

Redux Toolkit uses Immer inside slices, so mutations in reducers are fine. Everywhere else, treat state as immutable.

```typescript
// Wrong — mutating in a selector or component
state.items.push(newItem);

// Correct — outside RTK slice
const newItems = [...state.items, newItem];
```
