# Template: Connected Component (Redux + Async)

Use when the component connects to Redux state and dispatches actions or calls RTK Query hooks.

---

**File:** `src/features/[featureName]/components/[ComponentName]/[ComponentName].tsx`

```tsx
import React, { useEffect, useCallback } from 'react';
import { useAppDispatch, useAppSelector } from '../../../../store/store';
import { select[DataName], select[DataName]Status } from '../../store/[featureName]Selectors';
import { fetch[DataName], [actionName] } from '../../store/[featureName]Slice';

export const [ComponentName] = () => {
  const dispatch = useAppDispatch();
  const items = useAppSelector(select[DataName]);
  const status = useAppSelector(select[DataName]Status);

  useEffect(() => {
    if (status === 'idle') {
      dispatch(fetch[DataName]());
    }
  }, [dispatch, status]);

  const handle[Action] = useCallback(
    (id: string) => dispatch([actionName](id)),
    [dispatch]
  );

  if (status === 'loading') return <div>Loading...</div>;
  if (status === 'failed') return <div>Error loading data.</div>;

  return (
    <div>
      {items.map(item => (
        <div key={item.id}>
          {/* TODO: render item */}
        </div>
      ))}
    </div>
  );
};
```

---

## Fully Filled Example: ProductListPage (RTK Query)

```tsx
// src/features/products/components/ProductListPage/ProductListPage.tsx
import React, { useState, useCallback } from 'react';
import { useAppDispatch } from '../../../../store/store';
import { useGetProductsByCategoryQuery } from '../../store/productsApi';
import { addToCart } from '../../../cart/store/cartSlice';
import { ProductCard } from '../ProductCard';
import { Spinner } from '../../../../components/Spinner';
import { ErrorMessage } from '../../../../components/ErrorMessage';

interface ProductListPageProps {
  categoryId: string;
}

export const ProductListPage = ({ categoryId }: ProductListPageProps) => {
  const dispatch = useAppDispatch();
  const [addingProductId, setAddingProductId] = useState<string | null>(null);

  const {
    data: products = [],
    isLoading,
    isError,
    error,
  } = useGetProductsByCategoryQuery(categoryId);

  const handleAddToCart = useCallback(
    async (productId: string) => {
      setAddingProductId(productId);
      await dispatch(addToCart(productId));
      setAddingProductId(null);
    },
    [dispatch]
  );

  if (isLoading) return <Spinner />;
  if (isError) return <ErrorMessage message="Failed to load products" />;
  if (products.length === 0) return <p>No products found.</p>;

  return (
    <section aria-label="Product list">
      <ul className="product-grid">
        {products.map(product => (
          <li key={product.id}>
            <ProductCard
              product={product}
              onAddToCart={handleAddToCart}
              isLoading={addingProductId === product.id}
            />
          </li>
        ))}
      </ul>
    </section>
  );
};
```
