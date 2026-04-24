# TypeScript Guidelines for React

## Project Config

Enable strict mode in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true
  }
}
```

---

## Component Props

```typescript
// Prefer interface for component props
interface ButtonProps {
  label: string;
  variant?: 'primary' | 'secondary' | 'danger';
  isLoading?: boolean;
  disabled?: boolean;
  onClick: () => void;
}

// Extend HTML element props when wrapping a native element
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
  error?: string;
}

// Children props — use React.ReactNode
interface CardProps {
  title: string;
  children: React.ReactNode;
  footer?: React.ReactNode;
}
```

---

## Generic Components

```tsx
interface SelectProps<T> {
  options: T[];
  value: T | null;
  onChange: (value: T) => void;
  getLabel: (option: T) => string;
  getValue: (option: T) => string;
}

const Select = <T,>({ options, value, onChange, getLabel, getValue }: SelectProps<T>) => (
  <select
    value={value ? getValue(value) : ''}
    onChange={e => {
      const selected = options.find(o => getValue(o) === e.target.value) ?? null;
      if (selected) onChange(selected);
    }}
  >
    {options.map(option => (
      <option key={getValue(option)} value={getValue(option)}>
        {getLabel(option)}
      </option>
    ))}
  </select>
);

// Usage
<Select<Product>
  options={products}
  value={selectedProduct}
  onChange={setSelectedProduct}
  getLabel={p => p.name}
  getValue={p => p.id}
/>
```

---

## Event Handlers

```typescript
// Input change
const handleInputChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setSearch(e.target.value);
};

// Form submit
const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
};

// Button click (generic)
const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
  e.stopPropagation();
};

// Select change
const handleSelectChange = (e: React.ChangeEvent<HTMLSelectElement>) => {
  setCategory(e.target.value);
};

// Textarea change
const handleTextareaChange = (e: React.ChangeEvent<HTMLTextAreaElement>) => {
  setDescription(e.target.value);
};
```

---

## Redux State Types

```typescript
// Slice state — always define the type explicitly
interface AuthState {
  user: User | null;
  token: string | null;
  status: 'idle' | 'loading' | 'succeeded' | 'failed';
  error: string | null;
}

// Thunk return types
const fetchUser = createAsyncThunk<
  User,          // fulfilled return type
  string,        // first argument type
  { rejectValue: string } // thunkAPI type override
>('auth/fetchUser', async (userId, { rejectWithValue }) => {
  try {
    return await userApi.getById(userId);
  } catch (err) {
    return rejectWithValue((err as Error).message);
  }
});
```

---

## Utility Types in React Context

```typescript
// Discriminated union for request state
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'succeeded'; data: T }
  | { status: 'failed'; error: string };

// Usage in component
const render = (state: RequestState<Product[]>) => {
  switch (state.status) {
    case 'idle': return null;
    case 'loading': return <Spinner />;
    case 'succeeded': return <ProductList products={state.data} />;
    case 'failed': return <Error message={state.error} />;
  }
};
```

---

## Type Guards

```typescript
// Type guard function
const isProduct = (value: unknown): value is Product =>
  typeof value === 'object' &&
  value !== null &&
  'id' in value &&
  'name' in value &&
  'price' in value;

// Assertion function (throws instead of returning boolean)
const assertIsUser = (value: unknown): asserts value is User => {
  if (!isUser(value)) throw new Error('Expected User');
};
```

---

## Avoid These TypeScript Patterns

```typescript
// Wrong: any
const handleData = (data: any) => { ... };

// Wrong: type assertions without guards
const product = response as Product; // unsafe

// Wrong: non-null assertion without certainty
const element = document.getElementById('root')!; // risky

// Wrong: implicit any in callbacks
[1, 2, 3].map(item => item); // item is implicitly typed here, OK — but watch for edge cases

// Wrong: using object or {} as a type
const fn = (arg: object) => { ... }; // too broad

// Correct alternatives
const handleData = (data: unknown) => {
  if (isProduct(data)) { ... }
};
const product = parseProduct(response); // validated parsing function
const element = document.getElementById('root');
if (!element) throw new Error('Root element not found');
```

---

## Ref Typing

```typescript
// DOM element refs
const inputRef = useRef<HTMLInputElement>(null);
const divRef = useRef<HTMLDivElement>(null);

// Mutable value refs (not for DOM)
const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);
const countRef = useRef<number>(0);

// forwardRef with typed ref
const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, ...props }, ref) => (
    <div>
      <label>{label}</label>
      <input ref={ref} {...props} />
      {error && <span>{error}</span>}
    </div>
  )
);
Input.displayName = 'Input';
```
