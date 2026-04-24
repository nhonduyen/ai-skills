# Template: Redux Toolkit Slice

Use for managing feature state with async operations.

---

**File:** `src/features/[featureName]/store/[featureName]Slice.ts`

```typescript
import {
  createSlice,
  createAsyncThunk,
  createEntityAdapter,
  PayloadAction,
} from '@reduxjs/toolkit';
import type { RootState } from '../../../store/store';
import { [featureName]Api } from '../api/[featureName]Api';

// 1. Types
interface [EntityName] {
  id: string;
  // TODO: Entity fields
}

interface [FeatureName]State {
  status: 'idle' | 'loading' | 'succeeded' | 'failed';
  error: string | null;
  // TODO: Additional state fields
}

// 2. Entity adapter (remove if not a collection)
const [featureName]Adapter = createEntityAdapter<[EntityName]>({
  selectId: entity => entity.id,
});

// 3. Thunks
export const fetch[EntityName]s = createAsyncThunk<
  [EntityName][],
  void,
  { rejectValue: string }
>('[featureName]/fetchAll', async (_, { rejectWithValue }) => {
  try {
    return await [featureName]Api.getAll();
  } catch (err) {
    return rejectWithValue((err as Error).message);
  }
});

export const create[EntityName] = createAsyncThunk<
  [EntityName],
  Omit<[EntityName], 'id'>,
  { rejectValue: string }
>('[featureName]/create', async (data, { rejectWithValue }) => {
  try {
    return await [featureName]Api.create(data);
  } catch (err) {
    return rejectWithValue((err as Error).message);
  }
});

// 4. Slice
const initialState = [featureName]Adapter.getInitialState<[FeatureName]State>({
  status: 'idle',
  error: null,
});

export const [featureName]Slice = createSlice({
  name: '[featureName]',
  initialState,
  reducers: {
    // TODO: Synchronous actions
    [featureName]Reset: () => initialState,
  },
  extraReducers: builder => {
    builder
      .addCase(fetch[EntityName]s.pending, state => {
        state.status = 'loading';
        state.error = null;
      })
      .addCase(fetch[EntityName]s.fulfilled, (state, action) => {
        state.status = 'succeeded';
        [featureName]Adapter.setAll(state, action.payload);
      })
      .addCase(fetch[EntityName]s.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.payload ?? 'Unknown error';
      })
      .addCase(create[EntityName].fulfilled, (state, action) => {
        [featureName]Adapter.addOne(state, action.payload);
      });
  },
});

export const { [featureName]Reset } = [featureName]Slice.actions;
export default [featureName]Slice.reducer;

// 5. Selectors
const [featureName]BaseSelectors = [featureName]Adapter.getSelectors(
  (state: RootState) => state.[featureName]
);

export const selectAll[EntityName]s = [featureName]BaseSelectors.selectAll;
export const select[EntityName]ById = [featureName]BaseSelectors.selectById;
export const select[FeatureName]Status = (state: RootState) => state.[featureName].status;
export const select[FeatureName]Error = (state: RootState) => state.[featureName].error;
```

---

## Fully Filled Example: productsSlice.ts

```typescript
// src/features/products/store/productsSlice.ts
import {
  createSlice,
  createAsyncThunk,
  createEntityAdapter,
  createSelector,
} from '@reduxjs/toolkit';
import type { RootState } from '../../../store/store';
import { productService } from '../api/productService';
import type { Product, CreateProductDto } from '../types/products.types';

const productsAdapter = createEntityAdapter<Product>({
  selectId: p => p.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

interface ProductsState {
  status: 'idle' | 'loading' | 'succeeded' | 'failed';
  error: string | null;
  selectedId: string | null;
}

export const fetchProducts = createAsyncThunk<
  Product[],
  string,
  { rejectValue: string }
>('products/fetchAll', async (categoryId, { rejectWithValue }) => {
  try {
    return await productService.getByCategory(categoryId);
  } catch (err) {
    return rejectWithValue((err as Error).message);
  }
});

export const createProduct = createAsyncThunk<
  Product,
  CreateProductDto,
  { rejectValue: string }
>('products/create', async (dto, { rejectWithValue }) => {
  try {
    return await productService.create(dto);
  } catch (err) {
    return rejectWithValue((err as Error).message);
  }
});

const initialState = productsAdapter.getInitialState<ProductsState>({
  status: 'idle',
  error: null,
  selectedId: null,
});

export const productsSlice = createSlice({
  name: 'products',
  initialState,
  reducers: {
    productSelected: (state, action) => { state.selectedId = action.payload; },
    productDeselected: state => { state.selectedId = null; },
    productsReset: () => initialState,
  },
  extraReducers: builder => {
    builder
      .addCase(fetchProducts.pending, state => { state.status = 'loading'; state.error = null; })
      .addCase(fetchProducts.fulfilled, (state, action) => {
        state.status = 'succeeded';
        productsAdapter.setAll(state, action.payload);
      })
      .addCase(fetchProducts.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.payload ?? 'Failed to load products';
      })
      .addCase(createProduct.fulfilled, (state, action) => {
        productsAdapter.addOne(state, action.payload);
      });
  },
});

export const { productSelected, productDeselected, productsReset } = productsSlice.actions;
export default productsSlice.reducer;

// Base adapter selectors
const productSelectors = productsAdapter.getSelectors((state: RootState) => state.products);
export const selectAllProducts = productSelectors.selectAll;
export const selectProductById = productSelectors.selectById;

// Simple selectors
export const selectProductsStatus = (state: RootState) => state.products.status;
export const selectProductsError = (state: RootState) => state.products.error;
export const selectSelectedProductId = (state: RootState) => state.products.selectedId;

// Derived selectors
export const selectSelectedProduct = createSelector(
  selectAllProducts,
  selectSelectedProductId,
  (products, id) => (id ? products.find(p => p.id === id) ?? null : null)
);

export const selectInStockProducts = createSelector(
  selectAllProducts,
  products => products.filter(p => p.inStock)
);
```
