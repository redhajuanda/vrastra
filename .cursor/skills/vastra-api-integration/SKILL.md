---
name: vastra-api-integration
description: Documents API client setup, React Query integration, and request patterns for the Vastra template. Use when fetching data, creating API modules, or integrating with backend services.
---

# Vastra API Integration

## When to Use

- **API integration**: Feature needs backend communication, caching, shared data
- **Alternative (Zustand)**: Client-only state, no external API

## API Module Structure

Each domain module: `types.ts`, `api.ts`, `queries.ts`, `keys.ts`, `index.ts`

**Shared** (cross-feature): `lib/api/<domain>/`  
**Feature-specific**: `features/<feature>/api/<domain>/`

## URL Management

Define all endpoints in `~/config/urls.ts`. Use `generatePath` for params:

```typescript
// config/urls.ts
export const API_ENTITY_DETAIL = `${API_BASE_ENTITY}/:id`

// api.ts
import { generatePath } from 'react-router'
const url = generatePath(API_ENTITY_DETAIL, { id: params.entityId })
```

## API Functions

Use `fetcher` from `~/lib/fetcher` (internal APIs). For external APIs, create a dedicated Axios instance.

```typescript
import { fetcher } from '~/lib/fetcher'

export const fetchEntityList = async () => {
  const response = await fetcher.get<EntityData[]>(API_ENTITY_LIST)
  return response.data
}
```

## React Query

**Query keys** (`keys.ts`):
```typescript
export const entityKeys = {
  all: ['entities'] as const,
  lists: () => [...entityKeys.all, 'list'] as const,
  list: (params) => [...entityKeys.lists(), params] as const,
  details: () => [...entityKeys.all, 'detail'] as const,
  detail: (id: string) => [...entityKeys.details(), id] as const,
}
```

**Query hooks** (`queries.ts`):
```typescript
export const useEntityList = (params) =>
  useQuery({
    queryKey: entityKeys.list(params),
    queryFn: () => fetchEntityList(params),
  })

export const useCreateEntity = () => {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: createEntity,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: entityKeys.lists() }),
    onError: (err) => toast.error(err.response?.status === 403 ? 'No permission' : 'Failed'),
  })
}
```

## Type Naming

- `*Data` — API response types
- `*Payload` — Request body types
- `*Params` — Query/path params

## Data Transformation

Place in `features/<feature>/helpers/`:

```typescript
export const transformEntity = (data: EntityData): Entity => ({
  ...data,
  createdAt: new Date(data.createdAt),
})
```

## Additional Resources

See `.vastra/docs/api-integration-patterns.md` for full patterns.
