# API Integration Patterns

This document outlines the standardized patterns and best practices for integrating APIs within the project. It covers API client setup, request handling, error management, and data transformation patterns.

## Table of Contents
- [Overview](#overview)
- [When to Use API Integration](#when-to-use-api-integration)
- [Internal vs External APIs](#internal-vs-external-apis)
- [API URL Management](#api-url-management)
- [API Client Setup](#api-client-setup)
- [Authentication Patterns](#authentication-patterns)
- [Request Patterns](#request-patterns)
- [Data Transformation](#data-transformation)
- [React Query Integration](#react-query-integration)
- [Best Practices](#best-practices)

## Overview

The project uses a centralized fetcher (based on Axios) for API requests, with standardized patterns for handling requests, responses, and errors. All internal API integrations should use this fetcher to ensure consistency and maintainability.

## When to Use API Integration

Not every feature requires API integration. Choose the appropriate pattern based on your feature's needs:

### Use API Integration When
- Feature needs to communicate with external/backend services
- Data needs to be cached and synchronized (React Query)
- Multiple components need the same API data
- Example: Pokedex feature fetching Pokemon data from external API

### Use Alternative State Management When
- Feature only needs client-side state
- No external API calls required
- Simple CRUD operations with local data
- Example: Examples feature using Zustand for local state management

### API Module Structure
When implementing API integration, follow these structural patterns:

**Shared API Modules** (in `lib/api/`):
```typescript
// Example structure for shared/global API modules
lib/
  api/
    domain-name/     # Replace with your domain name
      index.ts      # Exports everything from the module
      types.ts      # API types for this domain
      api.ts        # API functions using fetcher
      queries.ts    # React Query hooks
      keys.ts       # Query keys
```

**Feature-Specific API Modules** (in `features/<feature>/api/`):
```typescript
// Example structure for feature-specific API modules
features/
  feature-name/
    api/
      domain-name/  # Replace with your domain name
        index.ts    # Exports everything from the module
        types.ts    # API types for this domain
        api.ts      # API functions
        queries.ts  # React Query hooks
        keys.ts     # Query keys
```

### Implementation Requirements
Each API domain module should be self-contained with:
- `types.ts` - Types specific to the API domain
- `api.ts` - API functions using the fetcher
- `queries.ts` - React Query hooks
- `keys.ts` - Query keys
- `index.ts` - Clean exports

### Location Guidelines
- Place in `lib/api/<domain>/` if the API functionality is:
  - Used across multiple features
  - Part of core application functionality
  - Needed for shared services (auth, user data, etc.)

- Place in `features/<feature>/api/<domain>/` if the API functionality is:
  - Specific to a single feature
  - Not needed outside the feature
  - Handles feature-specific business logic

### Real Examples from Codebase
1. **Feature-Specific API (Pokedex)**:
   ```typescript
   // Example of feature-specific API in Pokedex feature
   import { usePokemonList } from '~/features/pokedex/api/pokemon'
   ```

2. **Local State Management (Examples)**:
   ```typescript
   // Example of local state management without API
   import { useExampleStore } from '~/features/examples/stores/example-store'
   ```

## Internal vs External APIs

### Internal APIs (Sicepat Services)
- Use the centralized `fetcher` instance from `~/lib/fetcher`
- All endpoints are relative to `API_BASE_URL` defined in `~/config/urls.ts`
- Automatically includes authentication, role, and branch headers
- Handles token refresh for 401 responses

Example:
```typescript
import { fetcher } from '~/lib/fetcher'

export const fetchInternalData = async () => {
  const response = await fetcher.get('/internal-endpoint')
  return response.data
}
```

### External APIs (Third-party Services)
- Create a dedicated Axios instance with its own base URL
- Configure headers and interceptors specific to the external service
- Place the configuration in the feature's API folder

Example (from Pokedex feature):
```typescript
import axios from 'axios'

const pokeApi = axios.create({
  baseURL: 'https://pokeapi.co/api/v2/',
  // Add service-specific headers or configuration here
})

export const fetchPokemonList = async (params) => {
  const response = await pokeApi.get('pokemon', { params })
  return response.data
}
```

This separation ensures that:
- Internal services maintain consistent authentication and error handling
- External services can have their own configuration and error handling
- Each API client is properly scoped to its use case
- Code remains organized and maintainable

## API URL Management

All API endpoints must be defined in `src/config/urls.ts`. This ensures:
- Centralized management of API URLs
- Consistent environment-based URL switching
- Easy maintenance and updates of API endpoints
- Prevention of duplicate or inconsistent URLs
- Type-safe URL parameter handling using `generatePath`

Example URL management:
```typescript
// src/config/urls.ts

// API BASE URL and VERSION
export const API_BASE_URL = import.meta.env.MODE === 'production' 
  ? 'https://api.example.com' 
  : 'https://api.staging.example.com'
const V1_API_VERSION = '/v1'

// Domain-specific API URLs
const API_BASE_ENTITY = API_BASE_URL + V1_API_VERSION + '/entities'
export const API_ENTITY_LIST = API_BASE_ENTITY
export const API_ENTITY_DETAIL = `${API_BASE_ENTITY}/:id`

// Feature-specific API URLs
const API_BASE_FEATURE = API_BASE_URL + V1_API_VERSION + '/features'
export const API_FEATURE_ENDPOINT = `${API_BASE_FEATURE}/endpoint`
```

Usage in API modules:
```typescript
// src/features/example/api/entity/api.ts
import { generatePath } from 'react-router'
import { API_ENTITY_LIST, API_ENTITY_DETAIL } from '~/config/urls'
import type { EntityData, EntityDetailParams } from './types'

export const fetchEntityList = async (): Promise<EntityData[]> => {
  const response = await fetcher.get<EntityData[]>(API_ENTITY_LIST)
  return response.data
}

export const fetchEntityById = async (params: EntityDetailParams): Promise<EntityData> => {
  const url = generatePath(API_ENTITY_DETAIL, { id: params.entityId })
  const response = await fetcher.get<EntityData>(url)
  return response.data
}
```

Benefits of this approach:
- URLs are defined as constants with route parameters (e.g., `:id`)
- `generatePath` provides type-safe parameter replacement
- Consistent URL pattern across the application
- Easy to update URL patterns in one place
- Prevents typos in parameter names

## API Client Setup

### Base Configuration

```typescript
// src/lib/fetcher.ts
import axios from 'axios'
import { API_BASE_URL, API_REFRESH_TOKEN_URL } from '~/config/urls'
import { useUserStore } from '~/stores/user-store'

let isRefreshing = false

export const fetcher = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
    'X-Role': useUserStore.getState().roleId,
    'X-Branch': useUserStore.getState().branchId,
    Authorization: `Bearer ${useUserStore.getState().token}`,
  },
})

fetcher.interceptors.response.use(
  (response) => response,
  async (error) => {
    try {
      const { setUser, refreshToken } = useUserStore.getState()
      if (error.response.status === 401 && !isRefreshing && refreshToken) {
        isRefreshing = true
        const { data } = await fetcher.get(API_REFRESH_TOKEN_URL, {
          headers: { Authorization: `Bearer ${refreshToken}` },
        })
        setUser({ token: data.token, refreshToken: data.refresh_token })
        return fetcher(error.config)
      }
      return Promise.reject(error)
    } catch (error) {
      return Promise.reject(error)
    } finally {
      isRefreshing = false
    }
  },
)
```

The fetcher instance is pre-configured with:
- Base URL from configuration
- Content-Type header
- Role-based access control header
- Branch context header
- Authentication token
- Token refresh interceptor for handling 401 responses

## Authentication Patterns

### Token Management

```typescript
// src/hooks/use-auth.ts
export const useAuth = () => {
  const { token, refreshToken, setUser, clearUser } = useUser()
  const { isAuthenticated, resources, setAuth, clearAuth } = useAuthStore()

  const checkToken = useCallback(async (): Promise<boolean | undefined> => {
    if (token) {
      const res = await fetcher.get(`${API_CHECK_TOKEN_URL}`)
      const data = res.data
      if (!data.active && data.valid) {
        await refreshUsersToken()
        const refreshedTokenCheckRes = await fetcher.get(`${API_CHECK_TOKEN_URL}`)
        const refreshedTokenCheckData = refreshedTokenCheckRes.data
        return refreshedTokenCheckData.active && refreshedTokenCheckData.valid
      }
      return data.active && data.valid
    }
  }, [token])

  const refreshUsersToken = useCallback(async () => {
    try {
      const { data } = await fetcher.get(API_REFRESH_TOKEN_URL, {
        headers: { Authorization: `Bearer ${refreshToken}` },
      })
      setUser({ token: data.token, refreshToken: data.refresh_token })
      return true
    } catch (error) {
      clearUser()
      clearAuth()
      return false
    }
  }, [refreshToken, setUser, clearUser, clearAuth])

  return {
    checkToken,
    refreshUsersToken,
    // ... other auth methods
  }
}
```

## Request Patterns

### Feature-Specific API Modules

Organize API calls by feature in separate modules:

```typescript
// src/features/example/api/example-api.ts
import type { ExampleData, CreateExamplePayload, UpdateExamplePayload } from '../types'
import { fetcher } from '~/lib/fetcher'

export const exampleApi = {
  // GET request with query params
  getList: async (params: ListQueryParams) => {
    const response = await fetcher.get<ExampleData[]>('/examples', { params })
    return response.data
  },

  // GET request with path parameter
  getById: async (id: string) => {
    const response = await fetcher.get<ExampleData>(`/examples/${id}`)
    return response.data
  },

  // POST request with body
  create: async (data: CreateExamplePayload) => {
    const response = await fetcher.post<ExampleData>('/examples', data)
    return response.data
  },

  // PUT request with path parameter and body
  update: async (id: string, data: UpdateExamplePayload) => {
    const response = await fetcher.put<ExampleData>(`/examples/${id}`, data)
    return response.data
  },

  // DELETE request
  delete: async (id: string) => {
    await fetcher.delete(`/examples/${id}`)
  },
}
```

## React Query Integration

### Query Key Factory

Each domain module should have its own query keys in a dedicated `keys.ts` file:

```typescript
// src/lib/api/lookup/keys.ts
export const lookupKeys = {
  all: ['lookup'] as const,
  lists: () => [...lookupKeys.all, 'list'] as const,
  list: (params: LookupParams) => [...lookupKeys.lists(), params] as const,
}

// src/features/example/api/orders/keys.ts
export const orderKeys = {
  all: ['orders'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (params: ListQueryParams) => [...orderKeys.lists(), params] as const,
  details: () => [...orderKeys.all, 'detail'] as const,
  detail: (id: string) => [...orderKeys.details(), id] as const,
}

// src/features/example/api/products/keys.ts
export const productKeys = {
  all: ['products'] as const,
  lists: () => [...productKeys.all, 'list'] as const,
  list: (params: ListQueryParams) => [...productKeys.lists(), params] as const,
  details: () => [...productKeys.all, 'detail'] as const,
  detail: (id: string) => [...productKeys.details(), id] as const,
}
```

### Query Hooks

Each domain module should have its own query hooks in a dedicated `queries.ts` file:

```typescript
// src/lib/api/lookup/queries.ts
import { useQuery } from '@tanstack/react-query'
import { fetchLookupValues } from './api'
import { lookupKeys } from './keys'
import type { LookupParams, LookupResponse } from './types'

export const useLookupQuery = (params: LookupParams) => {
  return useQuery({
    queryKey: lookupKeys.list(params),
    queryFn: () => fetchLookupValues(params),
  })
}

// src/features/example/api/orders/queries.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { toast } from 'sonner'
import { fetchOrders, createOrder } from './api'
import { orderKeys } from './keys'
import type { OrderData, CreateOrderPayload } from './types'

export const useOrdersList = (params: ListQueryParams) => {
  return useQuery({
    queryKey: orderKeys.list(params),
    queryFn: () => fetchOrders(params),
    onError: (error) => {
      if (error.response?.status === 403) {
        toast.error('You do not have permission to view orders')
      } else {
        toast.error('Failed to fetch orders')
      }
    },
  })
}

export const useCreateOrder = () => {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: (data: CreateOrderPayload) => createOrder(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: orderKeys.lists() })
      toast.success('Order created successfully')
    },
    onError: (error) => {
      if (error.response?.status === 422) {
        toast.error('Invalid order data provided')
      } else if (error.response?.status === 403) {
        toast.error('You do not have permission to create orders')
      } else {
        toast.error('Failed to create order')
      }
    },
  })
}
```

Each domain's query hooks should:
- Import from relative paths within the domain folder (`./api`, `./keys`, `./types`)
- Use the domain's query keys for cache management
- Handle domain-specific error cases
- Follow consistent naming patterns within the domain

## Best Practices

1. **API Organization**
   - Group API calls by feature in dedicated api/ folders
   - Use consistent naming conventions for API modules
   - Keep API modules focused and single-responsibility
   - Always use the centralized fetcher instance
   - Document API endpoints and their purposes
   - Define all API URLs in `config/urls.ts`

2. **Type Safety**
   - Define comprehensive types for all API responses using `Data` suffix
   - Define request payload types using `Payload` suffix
   - Use TypeScript generics with fetcher for type-safe requests
   - Keep domain models separate from API types
   - Document type transformations

3. **Error Handling**
   - Use centralized error handling for standardized API responses
   - Implement custom error handling for endpoints with different error formats
   - Override standard error handling when specific messages or behaviors are needed
   - Keep error messages user-friendly and actionable
   - Log errors appropriately when needed
   - Use toast notifications consistently
   - Let the fetcher handle token refresh automatically

4. **React Query Usage**
   - Organize query keys by feature
   - Use proper query invalidation strategies
   - Implement optimistic updates where appropriate
   - Handle loading and error states
   - Use proper caching strategies
   - Configure proper retry and stale time settings

5. **Performance**
   - Implement request caching with React Query
   - Use proper query key structures
   - Handle pagination efficiently
   - Implement proper loading states
   - Use background fetching when appropriate
   - Monitor API response times

6. **Security**
   - Never expose sensitive data in logs
   - Use the pre-configured headers from fetcher
   - Handle authentication errors consistently
   - Implement proper CSRF protection
   - Validate all API responses
   - Use proper HTTP methods for operations

7. **Maintenance**
   - Keep API documentation up to date
   - Monitor API version compatibility
   - Implement proper logging for debugging
   - Use consistent error codes and messages

8. **Type Naming Conventions**
   - Use `Data` suffix for API response types (e.g., `UserData`, `ProductData`)
   - Use `Payload` suffix for request payload types (e.g., `CreateUserPayload`, `UpdateProductPayload`)
   - Keep domain model types without suffixes (e.g., `User`, `Product`)
   - Use descriptive names for query parameter types (e.g., `ListQueryParams`, `FilterOptions`)

### Type Definitions

```typescript
// src/features/example/types/index.ts

// Response data types
export interface ExampleData {
  id: string
  title: string
  description: string
  createdAt: string
  updatedAt: string
}

// Request payload types
export interface CreateExamplePayload {
  title: string
  description: string
}

export interface UpdateExamplePayload {
  title?: string
  description?: string
}

// Query parameter types
export interface ListQueryParams {
  page?: number
  limit?: number
  search?: string
  sortBy?: string
  sortOrder?: 'asc' | 'desc'
}

// Domain model (after transformation)
export interface Example {
  id: string
  title: string
  description: string
  createdAt: Date  // Transformed from string
  updatedAt: Date  // Transformed from string
}
```

## Data Transformation

### Feature Helpers

Place all feature-specific helper functions, including data transformations, in a `helpers` folder:

```typescript
// src/features/example/helpers/transform-example.ts
import type { ExampleData, Example } from '../types'

export const transformExample = (data: ExampleData): Example => ({
  id: data.id,
  title: data.title,
  description: data.description,
  createdAt: new Date(data.createdAt),
  updatedAt: new Date(data.updatedAt),
})

export const transformExampleList = (dataList: ExampleData[]): Example[] =>
  dataList.map(transformExample)
```