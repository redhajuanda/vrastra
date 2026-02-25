---
name: vastra-menu-config
description: Documents menu configuration, navigation structure, and permission-based menu items in the Vastra template. Use when adding menu items, configuring sidebar navigation, or setting up permission-based menus.
---

# Vastra Menu Configuration

## Location

`src/config/menu.ts` — type-safe navigation structure

## Structure

```typescript
export const MENU: MenuObject = {
  main: {
    navigations: [/* items */],
  },
  secondary: {
    group: 'Additional Tools',  // Optional section label
    navigations: [/* items */],
  },
}
```

## Menu Item Properties

| Property | Type | Description |
|----------|------|-------------|
| `title` | string | Display name |
| `url` | string | Path (required if no `items`) |
| `icon` | LucideIcon | Icon component |
| `resource` | string | Permission resource |
| `permissions` | string[] | Required permissions |
| `items` | SidebarNavigationObject[] | Nested sub-items |

## Path Usage

- **Direct**: Use path constants for top-level items
- **Nested**: Use `paths.build()` from `~/lib/path-builder`

```typescript
import { paths } from '~/lib/path-builder'
import { DASHBOARD_PATH, EXAMPLE_PATH, SETTINGS_PATH } from './paths'

{
  title: 'Dashboard',
  url: DASHBOARD_PATH,  // Direct
}
{
  title: 'Settings',
  url: paths.build(EXAMPLE_PATH, SETTINGS_PATH),  // Nested
}
```

## Permission-Based Menu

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
  ],
}
```

## Best Practices

- Use path constants from `paths.ts`, never hardcode URLs
- Consistent resource names across related items
- Limit nesting to 3 levels
- Icons from `lucide-react`

## Additional Resources

See `.vastra/docs/menu-configuration.md` for full patterns.
