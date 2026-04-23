# Generic API Service Pattern

This guide defines how to implement new API services in this codebase.

Primary reference:

- `src/services/responsible-gaming-ms/index.ts`

Related examples:

- Query modules with schema + transform
- Query modules with schema only
- Mutation modules using `useMutation` and `Result`

## Architecture overview

A service is usually composed of:

1. **Feature endpoint modules**
   - one file per endpoint (example: `get-loss-limitation-types.ts`)
   - contains zod schemas, inferred types, and optional response transformer
2. **Service index**
   - injects endpoints with RTK Query (`api.injectEndpoints`)
   - wires request config, schema validation, and optional transformers
   - exports generated hooks
3. **Optional mutation modules**
   - for flows that use custom fetch + domain error mapping
   - expose `use...Mutation` hook from `utils/hooks/query/use-mutation`

## 1) Endpoint module structure (query)

Recommended structure inside each endpoint module:

- `/* types */` section
- zod schemas (`...Schema`)
- inferred raw response type (`...IResponse`)
- normalized/transformed output types when needed
- `/* transformer helper */` section (optional)
- explicit exports: schema, transformer, types

### Example: schema + transform (normalized output)

Used by:

- `get-account-limitation-types.ts`
- `get-account-limitation-pending.ts`
- `get-loss-limitation-types.ts`
- `get-gambling-loss-limitation-details.ts`
- `get-self-exclusion.ts`

Pattern:

```ts
const responseSchema = baseResponseSchema.extend({
  responseObject: z.array(itemSchema),
});

type EndpointIResponse = z.infer<typeof responseSchema>;

type TransformedEndpointResponse = ReturnType<typeof transformEndpointResponse>;

const transformEndpointResponse = (response: EndpointIResponse) => {
  const normalized = response.responseObject.reduce((acc, item) => {
    acc[item.code] = item;
    return acc;
  }, {} as Record<string, typeof response.responseObject[number]>);

  return { normalized, list: response.responseObject };
};

export { responseSchema, transformEndpointResponse };
export type { EndpointIResponse, TransformedEndpointResponse };
```

### Example: schema only (no transform)

Used by:

- `get-automatic-withdrawal-limit.ts`
- `get-self-exclusion-types.ts`

Pattern:

```ts
const endpointResponseSchema = baseResponseSchema.extend({
  responseObject: responseObjectSchema,
});

type EndpointIResponse = z.infer<typeof endpointResponseSchema>;

export { endpointResponseSchema };
export type { EndpointIResponse };
```

## 2) Service index structure (RTK Query)

Use `api.injectEndpoints` and keep each endpoint declaration compact and consistent.

Pattern (query with transform):

```ts
featureX: build.query<TransformedFeatureXResponse, void>({
  query: () =>
    makeSelectAuthApiConfigWithStore({
      url: '/feature-x',
      method: 'GET',
      enrichRequestData: false,
    }),
  transformResponse: transformFeatureXResponse,
  rawResponseSchema: featureXResponseSchema,
}),
```

Pattern (query without transform):

```ts
featureY: build.query<FeatureYIResponse, void>({
  query: () =>
    makeSelectAuthApiConfigWithStore({
      url: '/feature-y',
      method: 'GET',
      enrichRequestData: false,
    }),
  responseSchema: featureYResponseSchema,
}),
```

### Schema usage rule

- Use `rawResponseSchema` when `transformResponse` is present.
- Use `responseSchema` when returning raw response shape.

### Hook exports

At the end of index, export generated hooks in one block:

```ts
export const {
  useFeatureXQuery,
  useFeatureYQuery,
} = enhancedApi;
```

## 3) Transformation guidelines

Transformers should do only domain shaping and derived flags, for example:

- normalize arrays into lookup maps by code
- preserve original list when needed (`list` + `normalized`)
- compute derived booleans and timestamps for UI decisions
- isolate country-specific behavior in transformer/helper layer

Seen in responsible-gaming examples:

- `pendingLimitsPresent` (`get-account-limitation-pending.ts`)
- `betingLimitReachedLabel`, `showBettingChart`, removal flags (`get-gambling-loss-limitation-details.ts`)
- active/permanent/revoke period flags (`get-self-exclusion.ts`)

## 4) Mutation module structure (custom)

When implementing non-RTK custom mutation flows, follow the structure used in `post-loss-limitation.ts`.

Recommended sections:

1. `/* types */`
   - payload schema (`post...PayloadSchema`)
   - response schema (`post...ResponseSchema`)
   - request/response/result types
2. `/* config */`
   - endpoint constant
   - `makePost...ApiConfig(payload)` returning `ReduxSelector<RequestApiDataIfNecessaryPayload>`
3. `/* fetcher */`
   - API call with `apiRequest.request`
   - map success/error to `Ok/Err` result
4. `/* hooks */`
   - expose `usePost...Mutation` using `useMutation(endpoint, { fn })`

Pattern:

```ts
const postFeatureEndpoint = '/feature/v1/action';

export function makePostFeatureApiConfig(
  payload: PostFeatureRequest,
): ReduxSelector<RequestApiDataIfNecessaryPayload> {
  return (state) => ({
    resourceId: postFeatureEndpoint,
    requestConfig: makeSelectAuthApiConfig({
      url: postFeatureEndpoint,
      method: 'POST',
      enrichRequestData: false,
      data: { requestObject: payload },
    })(state),
    skipDefaultServerErrorHandling: true,
    successSchemaValidator: postFeatureResponseSchema,
  });
}

const postFeatureFetcher = async (
  payload: PostFeatureRequest,
): Promise<PostFeatureServiceResponse> => {
  try {
    const apiConfig = makePostFeatureApiConfig(payload)(
      withCurrentStore((store) => store.getState()),
    );

    const response = await apiRequest.request<PostFeatureIResponse>(
      apiConfig.requestConfig,
    );

    return Ok(response.data);
  } catch {
    return Err({ type: 'UNKNOWN' });
  }
};

export const usePostFeatureMutation = () =>
  useMutation(postFeatureEndpoint, { fn: postFeatureFetcher });
```

## 5) Naming conventions

- Query file: `get-<feature>.ts`
- Mutation file: `post-<feature>.ts`
- Schema: `<feature>ResponseSchema`, `<feature>PayloadSchema`
- Raw type: `<Feature>IResponse`
- Transformed type: `Transformed<Feature>Response`
- Transformer: `transform<Feature>Response`
- Hook names:
  - RTK Query: `use<Feature>Query`
  - custom mutation: `usePost<Feature>Mutation`

## 6) Implementation checklist for a new service

1. Create endpoint module with zod schemas.
2. Infer and export request/response types from schemas.
3. Add transformer if response needs normalization/derived values.
4. Add endpoint to service index with `query`, schema, and transform if needed.
5. Export generated hooks from index.
6. For custom mutations, create config + fetcher + result mapping + mutation hook.
7. Keep endpoint URLs in constants and avoid hardcoded values in multiple places.
8. Keep domain logic in transformer/hooks, not inside view components.

## References

- `src/services/responsible-gaming-ms/index.ts`
- `src/services/responsible-gaming-ms/get-account-limitation-types.ts`
- `src/services/responsible-gaming-ms/get-account-limitation-pending.ts`
- `src/services/responsible-gaming-ms/get-automatic-withdrawal-limit.ts`
- `src/services/responsible-gaming-ms/get-gambling-loss-limitation-details.ts`
- `src/services/responsible-gaming-ms/get-loss-limitation-types.ts`
- `src/services/responsible-gaming-ms/get-self-exclusion-types.ts`
- `src/services/responsible-gaming-ms/get-self-exclusion.ts`
- `src/services/responsible-gaming-ms/post-loss-limitation.ts`
- `src/services/api/api.rtk.ts`
