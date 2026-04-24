# React Component Patterns

## Presentational vs Container Components

Modern React uses hooks instead of HOC containers, but the separation of concerns still applies:

- **Presentational components**: receive all data via props, contain no Redux or data-fetching logic, purely visual
- **Container / feature components**: connect to Redux, call RTK Query hooks, pass data down to presentational children

```tsx
// Presentational — pure, testable, reusable
interface ProductCardProps {
  name: string;
  price: number;
  imageUrl: string;
  onAddToCart: () => void;
}

export const ProductCard = ({ name, price, imageUrl, onAddToCart }: ProductCardProps) => (
  <div className="product-card">
    <img src={imageUrl} alt={name} />
    <h3>{name}</h3>
    <span>${price}</span>
    <button onClick={onAddToCart}>Add to Cart</button>
  </div>
);

// Container — connects to Redux, calls hooks
export const ProductCardContainer = ({ productId }: { productId: string }) => {
  const product = useSelector(selectProductById(productId));
  const dispatch = useAppDispatch();

  const handleAddToCart = useCallback(
    () => dispatch(addToCart(productId)),
    [dispatch, productId]
  );

  if (!product) return null;

  return (
    <ProductCard
      name={product.name}
      price={product.price}
      imageUrl={product.imageUrl}
      onAddToCart={handleAddToCart}
    />
  );
};
```

---

## Compound Components

Use for complex UI where multiple parts share implicit state (tabs, accordions, dropdowns).

```tsx
interface TabsContextValue {
  activeTab: string;
  setActiveTab: (id: string) => void;
}

const TabsContext = createContext<TabsContextValue | null>(null);

const useTabsContext = () => {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error('Must be used inside <Tabs>');
  return ctx;
};

export const Tabs = ({ children, defaultTab }: TabsProps) => {
  const [activeTab, setActiveTab] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
};

Tabs.Tab = ({ id, children }: TabProps) => {
  const { activeTab, setActiveTab } = useTabsContext();
  return (
    <button
      role="tab"
      aria-selected={activeTab === id}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  );
};

Tabs.Panel = ({ id, children }: TabPanelProps) => {
  const { activeTab } = useTabsContext();
  if (activeTab !== id) return null;
  return <div role="tabpanel">{children}</div>;
};

// Usage
<Tabs defaultTab="details">
  <Tabs.Tab id="details">Details</Tabs.Tab>
  <Tabs.Tab id="reviews">Reviews</Tabs.Tab>
  <Tabs.Panel id="details"><ProductDetails /></Tabs.Panel>
  <Tabs.Panel id="reviews"><ProductReviews /></Tabs.Panel>
</Tabs>
```

---

## Render Props (use sparingly — prefer hooks)

Acceptable for cases where a hook cannot work (e.g., measurement callbacks, animation values).

```tsx
interface MouseTrackerProps {
  children: (position: { x: number; y: number }) => React.ReactNode;
}

const MouseTracker = ({ children }: MouseTrackerProps) => {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={e => setPosition({ x: e.clientX, y: e.clientY })}>
      {children(position)}
    </div>
  );
};
```

---

## Error Boundaries

Use `react-error-boundary` package. Never write raw class-based error boundaries.

```tsx
import { ErrorBoundary } from 'react-error-boundary';

const FallbackComponent = ({ error, resetErrorBoundary }: FallbackProps) => (
  <div>
    <p>Something went wrong: {error.message}</p>
    <button onClick={resetErrorBoundary}>Try again</button>
  </div>
);

const FeaturePage = () => (
  <ErrorBoundary FallbackComponent={FallbackComponent}>
    <ProductList />
  </ErrorBoundary>
);
```

---

## Controlled vs Uncontrolled Forms

Prefer controlled forms with React state for simple forms. Use `react-hook-form` for complex forms with validation.

```tsx
// Simple controlled form
const LoginForm = ({ onSubmit }: { onSubmit: (values: LoginValues) => void }) => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    onSubmit({ email, password });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={e => setEmail(e.target.value)} />
      <input type="password" value={password} onChange={e => setPassword(e.target.value)} />
      <button type="submit">Login</button>
    </form>
  );
};

// Complex form with react-hook-form
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

const ProductForm = ({ onSubmit }: { onSubmit: (values: ProductFormValues) => void }) => {
  const { register, handleSubmit, formState: { errors } } = useForm<ProductFormValues>({
    resolver: zodResolver(productSchema),
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} />
      {errors.name && <span>{errors.name.message}</span>}
    </form>
  );
};
```

---

## React.memo — Use Judiciously

Apply `React.memo` only when profiling shows a component re-rendering unnecessarily and the re-render is expensive.

```tsx
// Correct — memoize a list item rendered many times with stable props
export const ProductCard = React.memo(({ product, onAddToCart }: ProductCardProps) => {
  return (...);
});

// Wrong — memoizing a component that always re-renders anyway (parent provides new refs each render)
export const SimpleLabel = React.memo(({ text }: { text: string }) => <span>{text}</span>);
// If the parent creates a new `text` reference each render, memo does nothing useful
```

---

## Portals for Modals and Tooltips

Render modals, tooltips, and overlays outside the normal DOM hierarchy using portals.

```tsx
import { createPortal } from 'react-dom';

const Modal = ({ isOpen, onClose, children }: ModalProps) => {
  if (!isOpen) return null;
  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={e => e.stopPropagation()}>
        {children}
      </div>
    </div>,
    document.getElementById('modal-root')!
  );
};
```
