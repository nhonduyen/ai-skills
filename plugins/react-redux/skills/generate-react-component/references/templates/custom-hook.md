# Template: Custom Hook

Use when encapsulating reusable stateful logic or side effects that are shared across components.

---

**File:** `src/features/[featureName]/hooks/use[HookName].ts`

```typescript
import { useState, useEffect, useCallback } from 'react';

interface Use[HookName]Options {
  // TODO: Define options/parameters
}

interface Use[HookName]Result {
  // TODO: Define return shape
  // data: [DataType] | null;
  // isLoading: boolean;
  // error: string | null;
  // [action]: () => void;
}

export const use[HookName] = (options: Use[HookName]Options): Use[HookName]Result => {
  // TODO: Implement hook

  return {
    // TODO: Return values
  };
};
```

---

## Fully Filled Example: useProductSearch

```typescript
// src/features/products/hooks/useProductSearch.ts
import { useState, useEffect, useCallback } from 'react';
import { useDebounce } from '../../../hooks/useDebounce';
import { useSearchProductsQuery } from '../store/productsApi';

interface UseProductSearchResult {
  searchTerm: string;
  setSearchTerm: (term: string) => void;
  results: Product[];
  isSearching: boolean;
  hasResults: boolean;
  clearSearch: () => void;
}

export const useProductSearch = (minLength = 2): UseProductSearchResult => {
  const [searchTerm, setSearchTerm] = useState('');
  const debouncedTerm = useDebounce(searchTerm, 300);

  const { data: results = [], isFetching: isSearching } = useSearchProductsQuery(
    debouncedTerm,
    { skip: debouncedTerm.length < minLength }
  );

  const clearSearch = useCallback(() => setSearchTerm(''), []);

  return {
    searchTerm,
    setSearchTerm,
    results,
    isSearching,
    hasResults: results.length > 0,
    clearSearch,
  };
};
```

---

## Fully Filled Example: usePagination

```typescript
// src/hooks/usePagination.ts
import { useState, useCallback } from 'react';

interface UsePaginationOptions {
  totalItems: number;
  itemsPerPage: number;
  initialPage?: number;
}

interface UsePaginationResult {
  currentPage: number;
  totalPages: number;
  hasNextPage: boolean;
  hasPrevPage: boolean;
  goToPage: (page: number) => void;
  nextPage: () => void;
  prevPage: () => void;
  pageOffset: number;
}

export const usePagination = ({
  totalItems,
  itemsPerPage,
  initialPage = 1,
}: UsePaginationOptions): UsePaginationResult => {
  const [currentPage, setCurrentPage] = useState(initialPage);
  const totalPages = Math.ceil(totalItems / itemsPerPage);

  const goToPage = useCallback(
    (page: number) => setCurrentPage(Math.min(Math.max(1, page), totalPages)),
    [totalPages]
  );

  const nextPage = useCallback(() => goToPage(currentPage + 1), [currentPage, goToPage]);
  const prevPage = useCallback(() => goToPage(currentPage - 1), [currentPage, goToPage]);

  return {
    currentPage,
    totalPages,
    hasNextPage: currentPage < totalPages,
    hasPrevPage: currentPage > 1,
    goToPage,
    nextPage,
    prevPage,
    pageOffset: (currentPage - 1) * itemsPerPage,
  };
};
```
