# React Performance Guidelines

## 1. Avoid Unnecessary Re-renders

### Understand what triggers re-renders
A component re-renders when:
1. Its state changes
2. Its parent re-renders (and passes new prop references)
3. A context it subscribes to changes

### Use stable references

```tsx
// Wrong — new array reference created every render, child always re-renders
const Parent = () => {
  const items = [1, 2, 3]; // new reference each render
  return <Child items={items} />;
};

// Correct — define outside component or use useMemo
const ITEMS = [1, 2, 3]; // stable reference

const Parent = () => <Child items={ITEMS} />;

// Or if derived from props/state:
const Parent = ({ categoryId }: { categoryId: string }) => {
  const items = useMemo(() => buildItems(categoryId), [categoryId]);
  return <Child items={items} />;
};
```

### Lift state carefully

Keep state as close to where it's needed as possible. State lifted too high causes wide re-render trees.

```tsx
// Wrong — lifting a modal's open state to a page-level component causes the whole page to re-render
const Page = () => {
  const [isModalOpen, setIsModalOpen] = useState(false); // affects the whole page tree
  return (
    <>
      <ExpensiveList />
      <ProductModal isOpen={isModalOpen} onClose={() => setIsModalOpen(false)} />
    </>
  );
};

// Correct — colocate modal state inside the component that controls it
const ProductSection = () => {
  const [isModalOpen, setIsModalOpen] = useState(false);
  return (
    <>
      <button onClick={() => setIsModalOpen(true)}>Open</button>
      <ProductModal isOpen={isModalOpen} onClose={() => setIsModalOpen(false)} />
    </>
  );
};
```

---

## 2. Code Splitting

### Lazy-load routes and heavy components

```tsx
import { lazy, Suspense } from 'react';

const ProductDetailPage = lazy(() => import('./pages/ProductDetailPage'));
const ChartDashboard = lazy(() => import('./components/ChartDashboard'));

const App = () => (
  <Suspense fallback={<PageSpinner />}>
    <Routes>
      <Route path="/products/:id" element={<ProductDetailPage />} />
    </Routes>
  </Suspense>
);
```

### Split large libraries dynamically

```typescript
// Load a heavy library only when needed
const handleExport = async () => {
  const { exportToCsv } = await import('./utils/csvExport');
  exportToCsv(data);
};
```

---

## 3. List Virtualization

For lists with more than ~50 items, virtualize with `@tanstack/react-virtual` or `react-window`.

```tsx
import { useVirtualizer } from '@tanstack/react-virtual';

const ProductList = ({ products }: { products: Product[] }) => {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: products.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 80, // estimated row height in px
    overscan: 5,
  });

  return (
    <div ref={parentRef} style={{ height: '600px', overflow: 'auto' }}>
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map(virtualItem => (
          <div
            key={virtualItem.key}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            <ProductCard product={products[virtualItem.index]} />
          </div>
        ))}
      </div>
    </div>
  );
};
```

---

## 4. Image Optimization

```tsx
// Use native lazy loading for below-fold images
<img
  src={product.imageUrl}
  alt={product.name}
  loading="lazy"
  width={300}
  height={200} // always specify dimensions to prevent layout shift
/>

// Use next/image (Next.js) or a similar optimizing wrapper when available
```

---

## 5. Selector Performance with Redux

Every call to `useSelector` subscribes to the store. Keep selectors fast.

```typescript
// Wrong — creates a new array every call, causing re-render even if data didn't change
const expensiveProducts = useAppSelector(state =>
  state.products.items.filter(p => p.price > 100) // new array reference always
);

// Correct — memoize with createSelector
const selectExpensiveProducts = createSelector(
  selectAllProducts,
  products => products.filter(p => p.price > 100)
);

const expensiveProducts = useAppSelector(selectExpensiveProducts); // only re-renders when result changes
```

---

## 6. Batching State Updates

React 18 automatically batches state updates inside event handlers and async operations (automatic batching). No manual `unstable_batchedUpdates` needed.

```tsx
// React 18: both setState calls are batched automatically, only one re-render
const handleClick = async () => {
  const data = await fetchData();
  setProducts(data.products); // batched
  setTotal(data.total);       // batched — single re-render
};
```

---

## 7. Web Workers for Heavy Computation

Offload CPU-intensive work (large data transforms, sorting, encryption) to a Web Worker.

```typescript
// worker.ts
self.addEventListener('message', (e: MessageEvent<{ data: RawData[] }>) => {
  const result = processHeavyData(e.data.data);
  self.postMessage(result);
});

// hook: useDataProcessor.ts
export const useDataProcessor = (rawData: RawData[]) => {
  const [result, setResult] = useState<ProcessedData | null>(null);
  const workerRef = useRef<Worker>();

  useEffect(() => {
    workerRef.current = new Worker(new URL('./worker.ts', import.meta.url));
    workerRef.current.onmessage = (e: MessageEvent<ProcessedData>) => setResult(e.data);
    return () => workerRef.current?.terminate();
  }, []);

  useEffect(() => {
    if (rawData.length > 0) {
      workerRef.current?.postMessage({ data: rawData });
    }
  }, [rawData]);

  return result;
};
```

---

## 8. Performance Profiling Checklist

Before optimizing, measure. Use React DevTools Profiler to identify actual bottlenecks.

- [ ] Use React DevTools Profiler — identify which components render most often
- [ ] Check if memoization is actually helping (compare render counts before/after)
- [ ] Use `why-did-you-render` library in development to spot unnecessary renders
- [ ] Lighthouse audit for page load performance (Core Web Vitals)
- [ ] Bundle analyzer (`vite-bundle-analyzer` or `webpack-bundle-analyzer`) to check bundle size
- [ ] Verify code-splitting is working (check Network tab for chunk loading)
