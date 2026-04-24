# Template: RTK Query API Slice

Use for server data fetching, caching, and mutations (replaces manual thunks + status state for most CRUD operations).

---

**File:** `src/features/[featureName]/store/[featureName]Api.ts`

```typescript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';
import type { RootState } from '../../../store/store';

export const [featureName]Api = createApi({
  reducerPath: '[featureName]Api',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api/[resource]',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) headers.set('Authorization', `Bearer ${token}`);
      return headers;
    },
  }),
  tagTypes: ['[EntityName]'],
  endpoints: builder => ({
    // GET list
    get[EntityName]s: builder.query<[EntityName][], [QueryParams]>({
      query: params => ({ url: '/', params }),
      providesTags: result =>
        result
          ? [
              ...result.map(({ id }) => ({ type: '[EntityName]' as const, id })),
              { type: '[EntityName]', id: 'LIST' },
            ]
          : [{ type: '[EntityName]', id: 'LIST' }],
    }),
    // GET single
    get[EntityName]ById: builder.query<[EntityName], string>({
      query: id => `/${id}`,
      providesTags: (_, __, id) => [{ type: '[EntityName]', id }],
    }),
    // POST
    create[EntityName]: builder.mutation<[EntityName], Create[EntityName]Dto>({
      query: body => ({ url: '/', method: 'POST', body }),
      invalidatesTags: [{ type: '[EntityName]', id: 'LIST' }],
    }),
    // PUT/PATCH
    update[EntityName]: builder.mutation<[EntityName], Update[EntityName]Dto>({
      query: ({ id, ...patch }) => ({ url: `/${id}`, method: 'PATCH', body: patch }),
      invalidatesTags: (_, __, { id }) => [{ type: '[EntityName]', id }],
    }),
    // DELETE
    delete[EntityName]: builder.mutation<void, string>({
      query: id => ({ url: `/${id}`, method: 'DELETE' }),
      invalidatesTags: (_, __, id) => [
        { type: '[EntityName]', id },
        { type: '[EntityName]', id: 'LIST' },
      ],
    }),
  }),
});

export const {
  useGet[EntityName]sQuery,
  useGet[EntityName]ByIdQuery,
  useCreate[EntityName]Mutation,
  useUpdate[EntityName]Mutation,
  useDelete[EntityName]Mutation,
} = [featureName]Api;
```

**Register in store.ts:**

```typescript
import { [featureName]Api } from '../features/[featureName]/store/[featureName]Api';

export const store = configureStore({
  reducer: {
    [[featureName]Api.reducerPath]: [featureName]Api.reducer,
    // ... other reducers
  },
  middleware: getDefaultMiddleware =>
    getDefaultMiddleware().concat([featureName]Api.middleware),
});
```

---

## Usage in Components

```tsx
// List with polling
const ProductList = ({ categoryId }: { categoryId: string }) => {
  const { data: products = [], isLoading, isError } = useGetProductsQuery(
    { categoryId },
    { pollingInterval: 30_000 } // refetch every 30s
  );

  if (isLoading) return <Spinner />;
  if (isError) return <ErrorMessage />;

  return <ul>{products.map(p => <ProductCard key={p.id} product={p} />)}</ul>;
};

// Mutation with loading state
const CreateProductForm = () => {
  const [createProduct, { isLoading, isError, error }] = useCreateProductMutation();

  const handleSubmit = async (values: CreateProductDto) => {
    try {
      const newProduct = await createProduct(values).unwrap();
      navigate(`/products/${newProduct.id}`);
    } catch {
      // error is already in `isError` / `error`
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {isError && <ErrorBanner error={error} />}
      <button type="submit" disabled={isLoading}>
        {isLoading ? 'Creating...' : 'Create Product'}
      </button>
    </form>
  );
};

// Skip query until prerequisite is available
const ProductDetail = ({ productId }: { productId: string | undefined }) => {
  const { data: product } = useGetProductByIdQuery(productId!, {
    skip: !productId,
  });
  ...
};
```
