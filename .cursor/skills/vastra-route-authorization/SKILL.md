---
name: vastra-route-authorization
description: Documents RouteGuard for route-level permission protection in the Vastra template. Use when protecting pages, implementing route authorization, or securing private routes.
---

# Vastra Route Authorization

## Security Layers

1. **AuthenticationLayer** — Is user logged in? (layout level)
2. **RouteGuard** — Does user have permission for this route? (page level)
3. **AccessLayer** — Should UI elements be visible? (component level)

## RouteGuard Usage

```tsx
import { RouteGuard } from '~/components/route-guard'

export default function DashboardPage() {
  return (
    <RouteGuard resource="dashboard" permissions={['view']}>
      <div>{/* Page content */}</div>
    </RouteGuard>
  )
}
```

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `resource` | string | required | Resource to check |
| `permissions` | string[] | - | Required permissions |
| `fallbackPath` | string | `/not-found` | Redirect when denied |
| `showToast` | boolean | false | Show error toast on denial |
| `deniedMessage` | string | default message | Custom error message |

## Best Practices

1. **Wrap entire page** — Place RouteGuard at top level; don't run data fetches before guard
2. **Combine with AccessLayer** — RouteGuard for page, AccessLayer for buttons/actions
3. **Consistent naming** — Same resource/permission names across routes and UI
4. **Early return** — Guard must wrap content so hooks don't run when unauthorized

## Common Patterns

```tsx
// Simple resource check
<RouteGuard resource="example">...</RouteGuard>

// With specific permissions
<RouteGuard resource="admin" permissions={['view', 'dashboard']}>...</RouteGuard>

// Custom fallback + toast
<RouteGuard resource="billing" fallbackPath={HOME_PATH} showToast deniedMessage="Billing access required">...</RouteGuard>
```

## Additional Resources

See `.vastra/docs/route-authorization.md` for full patterns.
