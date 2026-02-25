# Route Patterns and Organization

This document outlines the standardized patterns and organization for routing in the project. It covers route structure, file organization, and best practices for both simple and nested routes.

## Table of Contents
- [Overview](#overview)
- [Route Organization](#route-organization)
- [Route Module Pattern](#route-module-pattern)
- [Dynamic Routes](#dynamic-routes)
- [Nested Routes](#nested-routes)
- [Path Management](#path-management)
- [Code Splitting](#code-splitting)
- [Layout Structure](#layout-structure)
- [Best Practices](#best-practices)

## Overview

The project uses `react-router` with `createBrowserRouter` and implements code splitting for optimal performance. Routes are organized into public and private sections, each with their own layout:

```typescript
// src/routes/index.ts
import { createBrowserRouter } from 'react-router'
import PrivateLayout from '~/layouts/private-layout'
import PublicLayout from '~/layouts/public-layout'

const router = createBrowserRouter([
  {
    Component: PublicLayout,
    children: [CallbackRoute, AboutRoute, NotFoundRoute], // Public routes
  },
  {
    Component: PrivateLayout,
    children: [HomeRoute, DashboardRoute, PokedexRoute, ExampleRoute], // Private routes
  },
])
```

## Route Organization

Routes are organized in the `src/routes` directory where each folder represents a URL path segment. Each route follows a consistent pattern:

1. `index.ts` - Route Configuration
   - Exports the route object with path and component
   - Handles lazy loading of the page component
   - Defines child routes if any
   - Imports path constants from `~/config/paths`

2. `page.tsx` - Page Component
   - Contains the actual page implementation
   - Focuses on component composition
   - Imports feature components from respective feature folders
   - Handles page-specific logic (titles, data fetching, etc.)

Example folder structure:
```
src/routes/
├── index.ts                # Main router configuration
├── about/                  # /about (public)
│   ├── index.ts           # Route config
│   └── page.tsx           # Page implementation
├── dashboard/             # /dashboard (private)
│   ├── index.ts           # Route config
│   └── page.tsx           # Page implementation
└── not-found/             # 404 route (public)
    ├── index.ts           # Route config
    └── page.tsx           # Page implementation
```

Important rules:
1. Each route folder must have an `index.ts` and `page.tsx`
2. Always use named exports for route objects
3. Use lazy loading for page components
4. Use path constants from `~/config/paths`

## Route Module Pattern

Routes follow two main patterns depending on whether they need index routes:

1. **Simple Route Pattern** (for single-page routes):
```typescript
// src/routes/dashboard/index.ts
import { lazy } from 'react'
import type { RouteObject } from 'react-router'
import { DASHBOARD_PATH } from '~/config/paths'

const DashboardPage = lazy(() => import('./page'))

export const DashboardRoute: RouteObject = {
  path: DASHBOARD_PATH,
  Component: DashboardPage,
}

// src/routes/dashboard/page.tsx
export default function DashboardPage() {
  usePageTitle('Dashboard')
  // Page hooks and logic definitions

  return (
    <div>
      {/* Page components */}
    </div>
  )
}
```

2. **Index Route Pattern** (for routes with nested pages):
```typescript
// src/routes/example/index.ts
import type { RouteObject } from 'react-router'
import { EXAMPLE_PATH } from '~/config/paths'
import { ExampleDetailRoute } from './[id]'
import ExampleListPage from './page'

const IndexRoute = {
  index: true,
  Component: ExampleListPage,
}

export const ExampleRoute: RouteObject = {
  path: EXAMPLE_PATH,
  children: [IndexRoute, ExampleDetailRoute],
}

// src/routes/example/page.tsx
export default function ExampleListPage() {
  usePageTitle('Example')
  // Page hooks and logic definitions

  return (
    <div>
      {/* Page components */}
    </div>
  )
}
```

Benefits of this organization:
- Direct mapping between URLs and folder structure
- Clear separation between routing and feature implementation
- Co-location of index route with parent route configuration
- Easy to find pages by their URL path
- Consistent with React Router's index route pattern
- Pages focus on composition while components handle implementation
- All route paths are centralized in `config/paths.ts`

For routes with parameters or nested structures, see the [Dynamic Routes](#dynamic-routes) and [Nested Routes](#nested-routes) sections.

## Nested Routes

Nested routes allow organizing related routes in a hierarchy. They're useful for:
- Sharing common layouts
- Creating sub-sections within a feature
- Managing related route groups

1. **Route Configuration Pattern**: Define index route in parent's index.ts
   ```typescript
   // src/routes/settings/index.ts
   import type { RouteObject } from 'react-router'
   import { SETTINGS_PATH } from '~/config/paths'
   import { ProfileRoute } from './profile'
   import { SecurityRoute } from './security'
   import SettingsListPage from './page'

   const IndexRoute = {
     index: true,
     Component: SettingsListPage,
   }

   export const SettingsRoute: RouteObject = {
     path: SETTINGS_PATH,
     children: [IndexRoute, ProfileRoute, SecurityRoute], // Index route first
   }
   ```

2. **Folder Structure**: Keep index page at parent levels
   ```
   settings/
   ├── index.ts           # Parent route config with IndexRoute and child routes
   ├── page.tsx           # Settings index page (/settings)
   ├── profile/           # Profile section (/settings/profile)
   │   ├── index.ts       # Profile route config
   │   └── page.tsx       # Profile page implementation
   └── security/          # Security section (/settings/security)
       ├── index.ts       # Security route config
       └── page.tsx       # Security page implementation
   ```

3. **URL Pattern**: Use logical hierarchy in URLs
   ```typescript
   // Good
   /settings             // Index route (SettingsListPage)
   /settings/profile     // Profile route
   /settings/security    // Security route

   // Avoid
   /settings/list       // Don't use /list for index pages
   /settings/index      // Don't use /index
   /settings-profile    // Don't flatten hierarchy
   ```

4. **Path Constants**: Keep paths clean and hierarchical
   ```typescript
   // src/config/paths.ts
   export const SETTINGS_PATH = '/settings'
   export const SETTINGS_PROFILE_PATH = 'profile'     // relative to parent
   export const SETTINGS_SECURITY_PATH = 'security'   // relative to parent
   ```

Benefits of this approach:
- Clear and consistent pattern for index routes
- Better co-location of related route configurations
- Follows React Router's index route pattern
- Easier to understand the route hierarchy
- Maintainable route configuration
- Proper code splitting for each section

## Dynamic Routes

Dynamic routes (routes with URL parameters) follow these conventions:

1. **URL Pattern**: Use clean, resource-based URLs
   ```typescript
   // Good
   /example/:id         // e.g., /example/123
   /products/:id        // e.g., /products/456
   /users/:id/settings  // e.g., /users/789/settings

   // Avoid
   /example/detail/:id  // Too verbose
   /products/view/:id   // Unnecessary verb
   /users/profile/:id   // Redundant context
   ```

2. **Folder Structure**: Use brackets to denote dynamic segments
   ```
   example/
   ├── index.ts           # Route config with index and detail routes
   ├── page.tsx           # List/index page
   └── [id]/              # Detail view (/example/:id)
       ├── index.ts       # Detail route config
       └── page.tsx       # Detail page implementation
   ```

3. **Route Configuration**:
   ```typescript
   // src/routes/example/index.ts
   import type { RouteObject } from 'react-router'
   import { EXAMPLE_PATH } from '~/config/paths'
   import { ExampleDetailRoute } from './[id]'
   import ExamplePage from './page'

   const IndexRoute = {
     index: true,
     Component: ExamplePage,
   }

   export const ExampleRoute: RouteObject = {
     path: EXAMPLE_PATH,
     children: [IndexRoute, ExampleDetailRoute],
   }

   // src/routes/example/[id]/index.ts
   import type { RouteObject } from 'react-router'
   import ExampleDetailPage from './page'

   export const ExampleDetailRoute: RouteObject = {
     path: ':id',
     Component: ExampleDetailPage,
   }
   ```

4. **Page Components**:
   ```typescript
   // src/routes/example/page.tsx
   export default function ExamplePage() {
     usePageTitle('Example')
     // Example page hooks and logic definitions

     return (
       <div>
         {/* Example page components */}
       </div>
     )
   }

   // src/routes/example/[id]/page.tsx
   export default function ExampleDetailPage() {
     usePageTitle(example ? `Example: ${example.entityName}` : 'Example Detail')
     // Example detail page hooks and logic definitions

     return (
       <div>
         {/* Example detail page components */}
       </div>
     )
   }
   ```

5. **Path Constants**:
   ```typescript
   // src/config/paths.ts
   export const EXAMPLE_PATH = '/example'
   ```

Benefits of this approach:
- Cleaner, more modern URLs
- Follows REST principles
- Clear folder structure that matches URLs
- Consistent pattern for index and detail routes
- Better code organization with separate route configurations
- Proper use of nested routes with index routes
- Type-safe route configurations with RouteObject

## Path Management

All route paths are centralized in `src/config/paths.ts`. For nested routes, we use relative paths to maintain clean URLs:

```typescript
// src/config/paths.ts
// Root paths
export const HOME_PATH = '/'
export const NOT_FOUND_PATH = '*'

// Public paths
export const CALLBACK_PATH = '/callback'
export const ABOUT_PATH = '/about'

// Private paths
export const DASHBOARD_PATH = '/dashboard'
export const EXAMPLE_PATH = '/example'
export const EXAMPLE_DETAIL_PATH = ':id' // relative to parent path for nested routes
```

Key patterns:
1. Root paths start with `/` or are `*` for catch-all
2. Public/private paths are grouped and commented
3. Nested route paths are relative to parent (no leading `/`)
4. Comments indicate when a path is relative

## Code Splitting

The project implements automatic code splitting using React's `lazy` loading:

```typescript
// Lazy load route components
const ExamplePage = lazy(() => import('./page'))
```

## Layout Structure

Routes are organized into layouts for different access levels:

```typescript
// Public routes (no auth required)
{
  Component: PublicLayout,
  children: [CallbackRoute, AboutRoute, NotFoundRoute],
}

// Private routes (auth required)
{
  Component: PrivateLayout,
  children: [HomeRoute, DashboardRoute, ExampleRoute],
}
```

## Best Practices

1. **Route Organization**
   - Keep route files focused on routing and composition
   - Place page components next to their route configuration
   - Use lazy loading for all route components
   - Keep route paths clean and resource-based

2. **Page Components**
   - Keep pages focused on composition
   - Import components from feature folders
   - Handle route parameters and data fetching
   - Use proper page titles

3. **Path Management**
   - Define all paths in `src/config/paths.ts`
   - Use constants for route paths
   - Keep paths clean and REST-like

4. **Type Safety**
   - Use TypeScript's `RouteObject` type
   - Define proper types for route parameters
   - Type page components properly

5. **Code Splitting**
   - Always use lazy loading for route components
   - Consider lazy loading for large feature components
   - Implement proper loading states

---

**Note:** When adding new routes, ensure they follow these patterns and update the main router configuration in `src/routes/index.ts`. 