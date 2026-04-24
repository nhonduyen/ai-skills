# Template: Functional Component (Presentational)

Use when the component receives all data via props and contains no Redux or async logic.

---

**File:** `src/features/[featureName]/components/[ComponentName]/[ComponentName].tsx`

```tsx
import React from 'react';

interface [ComponentName]Props {
  // TODO: Define props
  // example:
  // title: string;
  // items: [ItemType][];
  // onItemClick: (id: string) => void;
  // isLoading?: boolean;
  // className?: string;
}

export const [ComponentName] = ({
  // TODO: Destructure props with defaults for optional ones
  // title,
  // items,
  // onItemClick,
  // isLoading = false,
  // className,
}: [ComponentName]Props) => {
  // TODO: Render UI

  return (
    <div>
      {/* TODO: Component content */}
    </div>
  );
};

[ComponentName].displayName = '[ComponentName]';
```

**File:** `src/features/[featureName]/components/[ComponentName]/index.ts`

```typescript
export { [ComponentName] } from './[ComponentName]';
export type { [ComponentName]Props } from './[ComponentName]'; // if props are exported
```

---

## Fully Filled Example: ProductCard

```tsx
// src/features/products/components/ProductCard/ProductCard.tsx
import React from 'react';
import type { Product } from '../../types/products.types';

interface ProductCardProps {
  product: Product;
  onAddToCart: (productId: string) => void;
  isLoading?: boolean;
  className?: string;
}

export const ProductCard = ({
  product,
  onAddToCart,
  isLoading = false,
  className,
}: ProductCardProps) => {
  const handleAddToCart = () => onAddToCart(product.id);

  return (
    <article className={`product-card ${className ?? ''}`}>
      <img
        src={product.imageUrl}
        alt={product.name}
        loading="lazy"
        width={300}
        height={200}
      />
      <div className="product-card__body">
        <h3 className="product-card__title">{product.name}</h3>
        <p className="product-card__price">${product.price.toFixed(2)}</p>
      </div>
      <button
        className="product-card__btn"
        onClick={handleAddToCart}
        disabled={isLoading || !product.inStock}
        aria-label={`Add ${product.name} to cart`}
      >
        {isLoading ? 'Adding...' : 'Add to Cart'}
      </button>
    </article>
  );
};

ProductCard.displayName = 'ProductCard';
```
