# React Hooks Patterns

## Custom Hook Structure

A custom hook is a function that starts with `use`, can call other hooks, and encapsulates reusable logic.

```typescript
// Pattern: encapsulate one concern
interface UseProductsResult {
  products: Product[];
  isLoading: boolean;
  error: string | null;
  refetch: () => void;
}

export const useProducts = (categoryId: string): UseProductsResult => {
  const { data: products = [], isLoading, error, refetch } = useGetProductsByCategoryQuery(categoryId);

  return {
    products,
    isLoading,
    error: error ? 'Failed to load products' : null,
    refetch,
  };
};
```

Rules:
- Name starts with `use`
- Returns a single object (not multiple values) unless the hook is a simple pair like `[value, setter]`
- Types the return value explicitly
- Has a single, clear responsibility

---

## Common Hook Patterns

### Data fetching hook (wrapping RTK Query)

```typescript
export const useProductDetail = (productId: string | undefined) => {
  const { data: product, isLoading, isError } = useGetProductQuery(productId!, {
    skip: !productId,
  });

  return { product, isLoading, isError };
};
```

### Form state hook (for simple forms)

```typescript
interface UseFormStateResult<T> {
  values: T;
  handleChange: (field: keyof T) => (e: React.ChangeEvent<HTMLInputElement>) => void;
  reset: () => void;
}

export const useFormState = <T extends Record<string, unknown>>(
  initialValues: T
): UseFormStateResult<T> => {
  const [values, setValues] = useState<T>(initialValues);

  const handleChange = useCallback(
    (field: keyof T) => (e: React.ChangeEvent<HTMLInputElement>) => {
      setValues(prev => ({ ...prev, [field]: e.target.value }));
    },
    []
  );

  const reset = useCallback(() => setValues(initialValues), [initialValues]);

  return { values, handleChange, reset };
};
```

### Toggle hook

```typescript
export const useToggle = (initialValue = false): [boolean, () => void, (val: boolean) => void] => {
  const [value, setValue] = useState(initialValue);
  const toggle = useCallback(() => setValue(v => !v), []);
  return [value, toggle, setValue];
};
```

### Debounce hook

```typescript
export const useDebounce = <T>(value: T, delay: number): T => {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
};
```

### Previous value hook

```typescript
export const usePrevious = <T>(value: T): T | undefined => {
  const ref = useRef<T>();
  useEffect(() => { ref.current = value; }, [value]);
  return ref.current;
};
```

### Outside click hook

```typescript
export const useOutsideClick = (callback: () => void) => {
  const ref = useRef<HTMLElement>(null);

  useEffect(() => {
    const handleClick = (event: MouseEvent) => {
      if (ref.current && !ref.current.contains(event.target as Node)) {
        callback();
      }
    };
    document.addEventListener('mousedown', handleClick);
    return () => document.removeEventListener('mousedown', handleClick);
  }, [callback]);

  return ref;
};
```

---

## useEffect Best Practices

### Separate effects by concern

```tsx
// Wrong — one effect doing multiple unrelated things
useEffect(() => {
  fetchUser(userId);
  document.title = `User ${userId}`;
  analytics.track('viewed', userId);
}, [userId]);

// Correct — one effect per concern
useEffect(() => { fetchUser(userId); }, [userId]);
useEffect(() => { document.title = `User ${userId}`; }, [userId]);
useEffect(() => { analytics.track('viewed', userId); }, [userId]);
```

### Always return a cleanup function when needed

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetchData(controller.signal).then(setData);
  return () => controller.abort();
}, [url]);
```

### Avoid stale closures with refs

```tsx
// Wrong — stale closure captures outdated `count`
const intervalRef = useRef<ReturnType<typeof setInterval>>();
useEffect(() => {
  intervalRef.current = setInterval(() => {
    console.log(count); // stale
  }, 1000);
  return () => clearInterval(intervalRef.current);
}, []); // count not in deps

// Correct — use a ref to always have the latest value
const countRef = useRef(count);
useEffect(() => { countRef.current = count; }, [count]);

useEffect(() => {
  const id = setInterval(() => {
    console.log(countRef.current); // always current
  }, 1000);
  return () => clearInterval(id);
}, []);
```

---

## useReducer for Complex Local State

Use `useReducer` instead of multiple related `useState` calls.

```tsx
type CartState = {
  items: CartItem[];
  couponCode: string | null;
  isCheckingOut: boolean;
};

type CartAction =
  | { type: 'ADD_ITEM'; payload: CartItem }
  | { type: 'REMOVE_ITEM'; payload: string }
  | { type: 'APPLY_COUPON'; payload: string }
  | { type: 'START_CHECKOUT' }
  | { type: 'CANCEL_CHECKOUT' };

const cartReducer = (state: CartState, action: CartAction): CartState => {
  switch (action.type) {
    case 'ADD_ITEM':
      return { ...state, items: [...state.items, action.payload] };
    case 'REMOVE_ITEM':
      return { ...state, items: state.items.filter(i => i.id !== action.payload) };
    case 'APPLY_COUPON':
      return { ...state, couponCode: action.payload };
    case 'START_CHECKOUT':
      return { ...state, isCheckingOut: true };
    case 'CANCEL_CHECKOUT':
      return { ...state, isCheckingOut: false };
    default:
      return state;
  }
};

const Cart = () => {
  const [state, dispatch] = useReducer(cartReducer, {
    items: [],
    couponCode: null,
    isCheckingOut: false,
  });
  ...
};
```

---

## Context for Cross-Cutting Concerns

Use React Context for theme, locale, auth (things that rarely change). Do NOT use Context for frequently-changing state — that causes unnecessary re-renders everywhere.

```tsx
interface ThemeContextValue {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextValue | null>(null);

export const ThemeProvider = ({ children }: { children: React.ReactNode }) => {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  const toggleTheme = useCallback(() => setTheme(t => t === 'light' ? 'dark' : 'light'), []);

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = (): ThemeContextValue => {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within ThemeProvider');
  return ctx;
};
```
