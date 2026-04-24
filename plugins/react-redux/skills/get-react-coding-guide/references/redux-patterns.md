# Redux Toolkit Patterns

## Slice Structure

```typescript
import { createSlice, createAsyncThunk, createEntityAdapter, PayloadAction } from '@reduxjs/toolkit';

// 1. Entity adapter for normalized state (use when storing a collection by ID)
const productsAdapter = createEntityAdapter<Product>({
  selectId: product => product.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

// 2. State type
interface ProductsState {
  status: 'idle' | 'loading' | 'succeeded' | 'failed';
  error: string | null;
  selectedId: string | null;
}

const initialState = productsAdapter.getInitialState<ProductsState>({
  status: 'idle',
  error: null,
  selectedId: null,
});

// 3. Async thunk — only orchestration, no business logic
export const fetchProducts = createAsyncThunk(
  'products/fetchAll',
  async (categoryId: string, { rejectWithValue }) => {
    try {
      return await productApi.getByCategory(categoryId);
    } catch (err) {
      return rejectWithValue((err as Error).message);
    }
  }
);

// 4. Slice
export const productsSlice = createSlice({
  name: 'products',
  initialState,
  reducers: {
    productSelected(state, action: PayloadAction<string>) {
      state.selectedId = action.payload;
    },
    productDeselected(state) {
      state.selectedId = null;
    },
  },
  extraReducers: builder => {
    builder
      .addCase(fetchProducts.pending, state => {
        state.status = 'loading';
        state.error = null;
      })
      .addCase(fetchProducts.fulfilled, (state, action) => {
        state.status = 'succeeded';
        productsAdapter.setAll(state, action.payload);
      })
      .addCase(fetchProducts.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.payload as string;
      });
  },
});

export const { productSelected, productDeselected } = productsSlice.actions;
export default productsSlice.reducer;
```

---

## Selectors with createSelector

Always memoize selectors that derive data from state. Flat selectors (returning raw state) do not need memoization.

```typescript
import { createSelector } from '@reduxjs/toolkit';
import type { RootState } from '../store';

// Base adapter selectors
export const {
  selectAll: selectAllProducts,
  selectById: selectProductById,
  selectIds: selectProductIds,
} = productsAdapter.getSelectors((state: RootState) => state.products);

// Simple selectors — no memoization needed (just reading raw state)
export const selectProductsStatus = (state: RootState) => state.products.status;
export const selectProductsError = (state: RootState) => state.products.error;
export const selectSelectedProductId = (state: RootState) => state.products.selectedId;

// Derived selectors — memoize with createSelector
export const selectSelectedProduct = createSelector(
  selectAllProducts,
  selectSelectedProductId,
  (products, selectedId) => products.find(p => p.id === selectedId) ?? null
);

export const selectAvailableProducts = createSelector(
  selectAllProducts,
  products => products.filter(p => p.inStock)
);

export const selectProductCountByCategory = createSelector(
  selectAllProducts,
  products =>
    products.reduce<Record<string, number>>((acc, p) => {
      acc[p.categoryId] = (acc[p.categoryId] ?? 0) + 1;
      return acc;
    }, {})
);

// Parameterized selector factory
export const makeSelectProductsByCategory = (categoryId: string) =>
  createSelector(
    selectAllProducts,
    products => products.filter(p => p.categoryId === categoryId)
  );
```

---

## RTK Query API Slice

Use RTK Query for data fetching instead of manual thunks + state management.

```typescript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const productsApi = createApi({
  reducerPath: 'productsApi',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) headers.set('Authorization', `Bearer ${token}`);
      return headers;
    },
  }),
  tagTypes: ['Product'],
  endpoints: builder => ({
    getProducts: builder.query<Product[], string>({
      query: categoryId => `/products?categoryId=${categoryId}`,
      providesTags: result =>
        result
          ? [...result.map(({ id }) => ({ type: 'Product' as const, id })), 'Product']
          : ['Product'],
    }),
    getProductById: builder.query<Product, string>({
      query: id => `/products/${id}`,
      providesTags: (_, __, id) => [{ type: 'Product', id }],
    }),
    createProduct: builder.mutation<Product, Partial<Product>>({
      query: body => ({ url: '/products', method: 'POST', body }),
      invalidatesTags: ['Product'],
    }),
    updateProduct: builder.mutation<Product, Pick<Product, 'id'> & Partial<Product>>({
      query: ({ id, ...patch }) => ({ url: `/products/${id}`, method: 'PATCH', body: patch }),
      invalidatesTags: (_, __, { id }) => [{ type: 'Product', id }],
    }),
    deleteProduct: builder.mutation<void, string>({
      query: id => ({ url: `/products/${id}`, method: 'DELETE' }),
      invalidatesTags: (_, __, id) => [{ type: 'Product', id }],
    }),
  }),
});

export const {
  useGetProductsQuery,
  useGetProductByIdQuery,
  useCreateProductMutation,
  useUpdateProductMutation,
  useDeleteProductMutation,
} = productsApi;
```

---

## Store Setup

```typescript
import { configureStore } from '@reduxjs/toolkit';
import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux';

export const store = configureStore({
  reducer: {
    products: productsSlice.reducer,
    auth: authSlice.reducer,
    [productsApi.reducerPath]: productsApi.reducer,
  },
  middleware: getDefaultMiddleware =>
    getDefaultMiddleware().concat(productsApi.middleware),
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

// Typed hooks — always use these instead of raw useSelector/useDispatch
export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

---

## Thunk Guidelines

- Thunks handle async orchestration only — no business logic
- Always handle errors with `rejectWithValue`
- Use `thunkAPI.getState()` to access current state if needed
- Use `thunkAPI.dispatch()` to dispatch other actions

```typescript
export const placeOrder = createAsyncThunk(
  'orders/place',
  async (orderData: PlaceOrderRequest, { getState, dispatch, rejectWithValue }) => {
    const { auth } = getState() as RootState;
    if (!auth.userId) return rejectWithValue('User not authenticated');

    try {
      const order = await orderApi.create({ ...orderData, userId: auth.userId });
      dispatch(cartCleared()); // clear cart after successful order
      return order;
    } catch (err) {
      return rejectWithValue((err as Error).message);
    }
  }
);
```

---

## Anti-Patterns to Avoid

| Anti-pattern | Correct approach |
|---|---|
| Using raw Redux (not RTK) | Always use Redux Toolkit |
| Putting derived data in slice state | Compute via `createSelector` |
| Dispatching inside selectors | Dispatch in event handlers or thunks |
| Storing non-serializable values in Redux | Keep Redux state plain JSON-serializable |
| Fetching in reducer | Fetch in thunks or RTK Query |
| Using `useSelector` with inline selector functions | Extract named selectors |
| Large monolithic slice | Split by feature domain |
| Calling `getState()` in a component | Use `useAppSelector` with a selector |
