# Menu Configuration

This document outlines the menu configuration system used in the application for defining navigation structure, including nested menus, permissions, icons, and grouping.

## Table of Contents
- [Overview](#overview)
- [Structure](#structure)
- [Types](#types)
- [Menu Item Properties](#menu-item-properties)
- [Path Building](#path-building)
- [Usage](#usage)
- [Best Practices](#best-practices)
- [Examples](#examples)

## Overview

The menu configuration system (`src/config/menu.ts`) provides a type-safe way to define the application's navigation structure. It supports multi-level nested menus, permission-based access control, menu grouping, and integration with Lucide React icons.

## Structure

The menu configuration is defined using the `MenuObject` type, which is a record of navigation sections. Each section can have an optional group label and contains an array of navigation items:

```typescript
export const MENU: MenuObject = {
  main: {
    // Main navigation items don't show group label
    navigations: [
      // Navigation items go here
    ],
  },
  secondary: {
    group: 'Additional Tools', // Optional group label
    navigations: [
      // Secondary navigation items
    ],
  },
}
```

## Types

### MenuObject

```typescript
type MenuObject = Record<string, {
  /** Group as the description for the navigations */
  group?: string
  /** Navigation items for the menu */
  navigations: SidebarNavigationObject[]
}>
```

### SidebarNavigationObject

```typescript
type SidebarNavigationObject = {
  /** Title for the navigation item */
  title: string
  /** URL or path for the navigation item */
  url?: string
  /** Icon for the navigation item */
  icon?: LucideIcon
  /** Nested navigation items */
  items?: SidebarNavigationObject[]
  /** To determine if the navigation should be shown based on the current users available resources */
  resource?: string
  /** To determine if the navigation should be shown based on the current users available permissions */
  permissions?: string[]
}
```

## Menu Item Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `title` | `string` | Yes | Display name of the menu item |
| `url` | `string` | No* | Navigation path (*Required if no `items`) |
| `icon` | `LucideIcon` | No | Lucide React icon component |
| `resource` | `string` | No | Permission resource identifier |
| `permissions` | `string[]` | No | Required permissions for access |
| `items` | `SidebarNavigationObject[]` | No | Array of sub-menu items |

## Path Building

The application uses a path builder utility (`src/lib/path-builder.ts`) to handle nested route paths consistently. This is particularly important when dealing with nested menu structures.

### Path Builder Functions

```typescript
// Available utility functions for path management
const paths = {
  // Combines multiple path segments
  build: (...segments: string[]): string

  // Joins parent and child paths
  join: (parent: string, child: string): string

  // Resolves relative path against parent
  resolve: (parentPath: string, relativePath: string): string
}
```

### When to Use Path Builder

1. **Direct Path Constants**
   - Use path constants directly for top-level menu items
   - No need for path building when using a single path constant
   ```typescript
   {
     title: 'Dashboard',
     url: DASHBOARD_PATH,  // Direct use of path constant
   }
   ```

2. **Nested Paths**
   - Use `paths.build()` when combining parent and child paths
   - Particularly useful for nested menu structures
   ```typescript
   {
     title: 'Settings',
     url: paths.build(DUMMY_PATH, DUMMY_SETTINGS_PATH),  // Combining parent and child paths
   }
   ```

### Current Pattern Example

```typescript
import { paths } from '~/lib/path-builder'
import {
  DASHBOARD_PATH,
  DUMMY_PATH,
  DUMMY_SETTINGS_PATH,
  EXAMPLE_PATH,
  HOME_PATH,
  POKEDEX_PATH,
} from './paths'

export const MENU: MenuObject = {
  main: {
    navigations: [
      {
        title: 'Home',
        url: HOME_PATH,  // Direct path constant
        icon: LayoutDashboard,
      },
      {
        title: 'Example',
        icon: BoxIcon,
        resource: 'example',
        items: [
          {
            title: 'List',
            url: EXAMPLE_PATH,  // Direct path constant
            icon: ListIcon,
          },
        ],
      },
      {
        title: 'Dummy',
        icon: BoxIcon,
        resource: 'dummy',
        items: [
          {
            title: 'List',
            url: DUMMY_PATH,  // Direct path constant
            icon: ListIcon,
          },
          {
            title: 'Settings',
            url: paths.build(DUMMY_PATH, DUMMY_SETTINGS_PATH),  // Combined paths
            icon: SettingsIcon,
          },
        ],
      },
    ],
  },
}
```

## Usage

### Basic Menu Section

```typescript
import { LayoutDashboard } from 'lucide-react'
import { DASHBOARD_PATH } from './paths'

export const MENU: MenuObject = {
  main: {
    // Main navigation typically doesn't show group label
    navigations: [
      {
        title: 'Dashboard',
        url: DASHBOARD_PATH,
        icon: LayoutDashboard,
      }
    ]
  }
}
```

### Grouped Menu Section

```typescript
{
  tools: {
    group: 'Development Tools', // This will show as a group label
    navigations: [
      {
        title: 'API Explorer',
        url: API_EXPLORER_PATH,
        icon: CodeIcon,
      },
      {
        title: 'Documentation',
        url: DOCS_PATH,
        icon: BookIcon,
      }
    ]
  }
}
```

### Protected Menu Item

```typescript
{
  title: 'Settings',
  url: SETTINGS_PATH,
  icon: SettingsIcon,
  resource: 'settings',
  permissions: ['view'],
}
```

### Nested Menu

```typescript
{
  title: 'Example',
  icon: BoxIcon,
  resource: 'example',
  items: [
    {
      title: 'List',
      url: EXAMPLE_PATH,
      icon: ListIcon,
      resource: 'example',
      permissions: ['view'],
    },
    // More sub-items...
  ],
}
```

## Best Practices

1. **Menu Grouping**
   - Use the `group` property to organize related navigation items
   - Main navigation section typically doesn't show group label
   - Keep group names concise and descriptive
   ```typescript
   {
     main: {
       // No group for main navigation
       navigations: [/* main items */]
     },
     settings: {
       group: 'System Settings',
       navigations: [/* settings items */]
     }
   }
   ```

2. **Path Constants**
   - Always use path constants from `paths.ts`
   - Avoid hardcoding URLs directly in menu items
   ```typescript
   // Good
   url: DASHBOARD_PATH
   // Bad
   url: '/dashboard'
   ```

3. **Permission Structure**
   - Use consistent resource names across related menu items
   - Apply permissions at the most specific level needed
   - Parent menu items can have a resource without permissions
   ```typescript
   {
     title: 'Admin',
     resource: 'admin', // Parent resource
     items: [
       {
         title: 'Users',
         resource: 'admin',
         permissions: ['view-users'], // Specific permission
       }
     ]
   }
   ```

4. **Icon Usage**
   - Import icons from 'lucide-react'
   - Use semantic icon names that match the menu item purpose
   - Maintain consistent icon style across similar menu items

5. **Nesting Guidelines**
   - Limit nesting to 3 levels for better UX
   - Group related items under meaningful parent items
   - Consider using a separator or group label for distinct sections

6. **Type Safety**
   - Leverage TypeScript types for menu configuration
   - Use the `MenuObject` and `SidebarNavigationObject` types
   - Ensure all required properties are provided

7. **Path Management**
   - Use path constants from `paths.ts` for all URLs
   - Use path builder only when combining parent/child paths
   - Keep path segments as constants in `paths.ts`
   ```typescript
   // Good
   url: DASHBOARD_PATH  // Direct path constant
   url: paths.build(DUMMY_PATH, DUMMY_SETTINGS_PATH)  // Combined paths

   // Bad
   url: '/dashboard'  // Hardcoded path
   url: paths.build(DUMMY_PATH, 'settings')  // String literal segment
   ```

## Examples

### Complete Menu Structure with Groups

```typescript
import { BoxIcon, LayoutDashboard, ListIcon, SettingsIcon, ToolIcon } from 'lucide-react'
import { paths } from '~/lib/path-builder'
import { 
  DASHBOARD_PATH, 
  EXAMPLE_PATH, 
  SETTINGS_PATH, 
  TOOLS_PATH 
} from './paths'

export const MENU: MenuObject = {
  main: {
    // Main navigation doesn't show group label
    navigations: [
      {
        title: 'Dashboard',
        url: DASHBOARD_PATH,
        icon: LayoutDashboard,
      },
      {
        title: 'Example',
        icon: BoxIcon,
        resource: 'example',
        items: [
          {
            title: 'List',
            resource: 'example',
            permissions: ['view'],
            url: EXAMPLE_PATH,
            icon: ListIcon,
          },
          {
            title: 'Settings',
            resource: 'example',
            permissions: ['settings'],
            // Example of using path builder for nested route
            url: paths.build(EXAMPLE_PATH, SETTINGS_PATH),
            icon: SettingsIcon,
          },
        ],
      },
    ],
  },
  tools: {
    group: 'Development Tools',
    navigations: [
      {
        title: 'System Tools',
        url: TOOLS_PATH,
        icon: ToolIcon,
        resource: 'tools',
        permissions: ['access'],
      },
    ],
  },
}
```

### Feature-based Grouping

```typescript
import { LockIcon, ListIcon, ShieldIcon, UsersIcon } from 'lucide-react'
import { paths } from '~/lib/path-builder'
import {
  ADMIN_PATH,
  ADMIN_USERS_PATH,
  ADMIN_ROLES_PATH,
  PERMISSIONS_PATH
} from './paths'

{
  main: {
    navigations: [
      // Main navigation items
    ]
  },
  userManagement: {
    group: 'User Administration',
    navigations: [
      {
        title: 'User Management',
        icon: UsersIcon,
        resource: 'users',
        items: [
          {
            title: 'User List',
            url: ADMIN_USERS_PATH,  // Direct path for top-level route
            icon: ListIcon,
            resource: 'users',
            permissions: ['view'],
          },
          {
            title: 'Roles',
            // Example of combining admin path with roles path
            url: paths.build(ADMIN_PATH, ADMIN_ROLES_PATH),
            icon: ShieldIcon,
            resource: 'users',
            permissions: ['manage-roles'],
          },
        ],
      },
    ],
  },
  settings: {
    group: 'System Settings',
    navigations: [
      {
        title: 'Permissions',
        url: PERMISSIONS_PATH,
        icon: LockIcon,
        resource: 'users',
        permissions: ['manage-permissions'],
      },
    ],
  },
}
```

This structure demonstrates:
- Logical grouping of navigation sections
- Proper use of group labels
- Consistent resource naming
- Granular permission control
- Semantic icon usage
- Path builder usage for nested routes
- Direct path constants for top-level routes