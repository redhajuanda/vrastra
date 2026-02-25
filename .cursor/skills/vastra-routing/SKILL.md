---
name: vastra-routing
description: Documents route organization, file structure, dynamic/nested routes, and path management for the Vastra template. Use when adding routes, configuring navigation, or organizing route files.
---

# Vastra Routing

## Route Folder Structure

Each route folder must have:
- `index.ts` — route config, lazy loading, path
- `page.tsx` — page implementation

```
src/routes/
├── index.ts           # Main router
├── dashboard/
│   ├── index.ts       # Route config
│   └── page.tsx       # Page
└── example/
    ├── index.ts
    ├── page.tsx       # List page
    └── [id]/          # Dynamic segment
        ├── index.ts
        └── page.tsx   # Detail page
```

## Path Management

All paths in `~/config/paths.ts`. Use constants, never hardcode URLs.

```typescript
// paths.ts
export const EXAMPLE_PATH = '/example'
export const EXAMPLE_DETAIL_PATH = ':id'  // relative for nested
```

## Route Patterns

### Simple Route
```typescript
// routes/dashboard/index.ts
import { lazy } from 'react'
import type { RouteObject } from 'react-router'
import { DASHBOARD_PATH } from '~/config/paths'

const DashboardPage = lazy(() => import('./page'))

export const DashboardRoute: RouteObject = {
  path: DASHBOARD_PATH,
  Component: DashboardPage,
}
```

### Index + Nested Route
```typescript
// routes/example/index.ts
const IndexRoute = { index: true, Component: ExampleListPage }
export const ExampleRoute: RouteObject = {
  path: EXAMPLE_PATH,
  children: [IndexRoute, ExampleDetailRoute],
}

// routes/example/[id]/index.ts
export const ExampleDetailRoute: RouteObject = {
  path: ':id',
  Component: ExampleDetailPage,
}
```

## Key Rules

- Use `lazy()` for all page components
- Use path constants from `~/config/paths`
- Nested paths: relative (e.g., `:id`), no leading `/`
- Layouts: PublicLayout (public routes), PrivateLayout (auth required)

## Additional Resources

See `.vastra/docs/route-patterns.md` for full patterns.
