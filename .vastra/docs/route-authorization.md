# Route Authorization Patterns

This document outlines the patterns and best practices for implementing route-level authorization in the application. It covers the difference between authentication and authorization, when to use route guards, and how to properly secure routes.

## Table of Contents
- [Overview](#overview)
- [Authentication vs Authorization](#authentication-vs-authorization)
- [RouteGuard Component](#routeguard-component)
- [Usage Patterns](#usage-patterns)
- [Best Practices](#best-practices)
- [Common Scenarios](#common-scenarios)
- [Testing Route Authorization](#testing-route-authorization)

## Overview

Route authorization ensures that authenticated users can only access routes they have permission for. While the `AuthenticationLayer` verifies that users are logged in, and `AccessLayer` controls UI element visibility, `RouteGuard` prevents unauthorized access to entire routes.

### Security Layers

The application implements a three-layer security model:

1. **Authentication Layer** (`AuthenticationLayer`)
   - Verifies user is logged in
   - Validates tokens
   - Redirects to login if not authenticated
   - Applied at layout level (PrivateLayout)

2. **Route Authorization** (`RouteGuard`)
   - Verifies user has permission to access specific routes
   - Redirects to fallback route if unauthorized
   - Applied at page/route level

3. **UI Authorization** (`AccessLayer`)
   - Controls visibility of UI elements (buttons, menus, etc.)
   - Applied at component level

## Authentication vs Authorization

Understanding the difference is crucial:

**Authentication** - "Who are you?"
- Verifies user identity
- Validates login credentials and tokens
- Handled by `AuthenticationLayer`

**Authorization** - "What are you allowed to do?"
- Verifies user permissions
- Checks access rights for resources and actions
- Handled by `RouteGuard` (routes) and `AccessLayer` (UI)

### Example Flow

```
1. User tries to access /dashboard
2. AuthenticationLayer checks: Is user logged in?
   ❌ No → Redirect to login
   ✅ Yes → Fetch user permissions → Continue
3. RouteGuard checks: Does user have 'dashboard' resource with 'view' permission?
   ❌ No → Redirect to home page + show error toast
   ✅ Yes → Show dashboard page
4. AccessLayer checks: Should "Create" button be visible?
   ❌ No (missing 'create' permission) → Hide button
   ✅ Yes → Show button
```

## RouteGuard Component

The `RouteGuard` component provides declarative route-level authorization.

### Import

```tsx
import { RouteGuard } from '~/components/route-guard'
```

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `resource` | `string` | Yes | - | The resource/feature to check permission for |
| `permissions` | `string[]` | No | - | Array of permissions required to access the route |
| `children` | `ReactNode` | Yes | - | Page content to render if access is granted |
| `fallbackPath` | `string` | No | `'/not-found'` | Path to redirect to if access is denied |
| `showToast` | `boolean` | No | `false` | Whether to show error toast on access denial |
| `deniedMessage` | `string` | No | `'You do not have permission to access {path} page'` | Custom error message |

### Basic Usage

```tsx
import { RouteGuard } from '~/components/route-guard'

export default function DashboardPage() {
  return (
    <RouteGuard resource="dashboard" permissions={['view']}>
      <div>
        <h1>Dashboard</h1>
        {/* Dashboard content */}
      </div>
    </RouteGuard>
  )
}
```

## Usage Patterns

### Pattern 1: Simple Resource Check

Check if user has access to a resource without specific permissions:

```tsx
export default function ExamplePage() {
  usePageTitle('Example')

  return (
    <RouteGuard resource="example">
      <div className="container mx-auto">
        <h1>Example Page</h1>
        {/* Page content */}
      </div>
    </RouteGuard>
  )
}
```

### Pattern 2: Specific Permission Check

Require specific permissions for route access:

```tsx
export default function AdminDashboardPage() {
  usePageTitle('Admin Dashboard')

  return (
    <RouteGuard resource="admin" permissions={['view', 'dashboard']}>
      <div className="container mx-auto">
        <h1>Admin Dashboard</h1>
        {/* Admin content */}
      </div>
    </RouteGuard>
  )
}
```

### Pattern 3: Custom Fallback Path

Redirect unauthorized users to a specific page instead of the default not-found page:

```tsx
import { HOME_PATH } from '~/config/paths'

export default function AdminSettingsPage() {
  usePageTitle('Admin Settings')

  return (
    <RouteGuard 
      resource="admin" 
      permissions={['settings', 'manage']}
      fallbackPath={HOME_PATH}
      showToast
      deniedMessage="Admin access required for settings"
    >
      <div className="container mx-auto">
        <h1>Admin Settings</h1>
        {/* Settings content */}
      </div>
    </RouteGuard>
  )
}
```

### Pattern 4: With Toast Notification

Enable toast notification for user feedback:

```tsx
export default function BillingPage() {
  usePageTitle('Billing')

  return (
    <RouteGuard 
      resource="billing" 
      permissions={['view']}
      showToast
      deniedMessage="Billing access requires additional permissions. Please contact your administrator."
    >
      <div className="container mx-auto">
        <h1>Billing</h1>
        {/* Billing content */}
      </div>
    </RouteGuard>
  )
}
```

### Pattern 5: Silent Redirect (Default)

Redirect without showing toast notification (default behavior):

```tsx
export default function ReportsPage() {
  usePageTitle('Reports')

  return (
    <RouteGuard 
      resource="reports" 
      permissions={['view']}
    >
      <div className="container mx-auto">
        <h1>Reports</h1>
        {/* Reports content */}
      </div>
    </RouteGuard>
  )
}
```

### Pattern 6: Detail/Dynamic Routes

Protect dynamic routes with parameters:

```tsx
import { useParams } from 'react-router'

export default function ExampleDetailPage() {
  const { id } = useParams()
  usePageTitle('Example Detail')

  return (
    <RouteGuard resource="example" permissions={['view']}>
      <div className="container mx-auto">
        <h1>Example Detail: {id}</h1>
        {/* Detail content */}
      </div>
    </RouteGuard>
  )
}
```

## Best Practices

### 1. Apply to All Protected Routes

Every private route that requires specific permissions should use `RouteGuard`:

```tsx
// Good - Protected route
export default function ProtectedPage() {
  return (
    <RouteGuard resource="protected" permissions={['view']}>
      <div>Protected Content</div>
    </RouteGuard>
  )
}

// Bad - Missing route guard
export default function ProtectedPage() {
  return <div>Protected Content</div> // Anyone can access this!
}
```

### 2. Combine with AccessLayer for UI Elements

Use `RouteGuard` for the page and `AccessLayer` for specific UI elements:

```tsx
export default function DashboardPage() {
  return (
    <RouteGuard resource="dashboard" permissions={['view']}>
      <div className="container mx-auto space-y-6">
        <h1>Dashboard</h1>
        
        {/* Protected action button */}
        <AccessLayer resource="dashboard" permissions={['create']}>
          <Button onClick={handleCreate}>Create New</Button>
        </AccessLayer>

        {/* Dashboard content */}
      </div>
    </RouteGuard>
  )
}
```

### 3. Consistent Permission Naming

Use consistent resource and permission names across routes and UI:

```tsx
// Route level
<RouteGuard resource="example" permissions={['view']} />

// UI level (within the same page)
<AccessLayer resource="example" permissions={['create']} />
<AccessLayer resource="example" permissions={['edit']} />
<AccessLayer resource="example" permissions={['delete']} />
```

### 4. Early Return Pattern

Place `RouteGuard` at the top level of your page component:

```tsx
// Good - Guard wraps entire page
export default function ExamplePage() {
  usePageTitle('Example')
  
  return (
    <RouteGuard resource="example" permissions={['view']}>
      <div>
        {/* Page content */}
      </div>
    </RouteGuard>
  )
}

// Bad - Guard inside content (hooks executed before guard check)
export default function ExamplePage() {
  usePageTitle('Example')
  const data = useQuery(...)  // This runs even if user doesn't have access!
  
  return (
    <div>
      <RouteGuard resource="example" permissions={['view']}>
        {/* Page content */}
      </RouteGuard>
    </div>
  )
}
```

### 5. Resource Hierarchy

Match route guards with your resource hierarchy:

```tsx
// Parent route - require base resource
export default function SettingsPage() {
  return (
    <RouteGuard resource="settings">
      {/* Settings content */}
    </RouteGuard>
  )
}

// Child route - require specific permission
export default function SecuritySettingsPage() {
  return (
    <RouteGuard resource="settings" permissions={['manage-security']}>
      {/* Security settings content */}
    </RouteGuard>
  )
}
```

### 6. Appropriate Fallback Paths

Choose fallback paths that make sense for your use case:

```tsx
// Default behavior - redirect to not-found (most common)
<RouteGuard resource="reports" permissions={['view']} />

// Top-level feature - redirect to home with notification
<RouteGuard resource="reports" fallbackPath={HOME_PATH} showToast />

// Sub-feature - redirect to parent feature
<RouteGuard resource="reports" permissions={['advanced']} fallbackPath={REPORTS_PATH} showToast />
```

### 7. Toast Notifications

Use toast notifications judiciously:

```tsx
// Default: Silent redirect (recommended for most cases)
<RouteGuard resource="feature" permissions={['view']} />

// With toast: When user should know why they were redirected
<RouteGuard 
  resource="admin" 
  permissions={['access']}
  showToast
  deniedMessage="Admin privileges required"
/>

// With custom fallback + toast: Maximum user feedback
<RouteGuard
  resource="billing"
  permissions={['view']}
  fallbackPath={HOME_PATH}
  showToast
  deniedMessage="Please contact support for billing access"
/>
```

### 8. Documentation

Document permission requirements in route files:

```tsx
/**
 * Admin Dashboard Page
 * 
 * Requires:
 * - Resource: "admin"
 * - Permissions: ["view", "dashboard"]
 */
export default function AdminDashboardPage() {
  return (
    <RouteGuard resource="admin" permissions={['view', 'dashboard']}>
      {/* Content */}
    </RouteGuard>
  )
}
```

## Common Scenarios

### Scenario 1: Public vs Private Routes

Public routes (no guard needed):
- Landing page
- About page
- Login/Callback pages

Private routes (guard needed):
- Dashboard
- User-specific features
- Admin panels

### Scenario 2: CRUD Operations

Different permission levels for CRUD:

```tsx
// List page - requires 'view'
export default function ItemListPage() {
  return (
    <RouteGuard resource="items" permissions={['view']}>
      <div>
        <ItemList />
        {/* Create button protected by AccessLayer */}
        <AccessLayer resource="items" permissions={['create']}>
          <Button>Create</Button>
        </AccessLayer>
      </div>
    </RouteGuard>
  )
}

// Create page - requires 'create'
export default function ItemCreatePage() {
  return (
    <RouteGuard resource="items" permissions={['create']}>
      <ItemForm mode="create" />
    </RouteGuard>
  )
}

// Edit page - requires 'edit'
export default function ItemEditPage() {
  return (
    <RouteGuard resource="items" permissions={['edit']}>
      <ItemForm mode="edit" />
    </RouteGuard>
  )
}
```

### Scenario 3: Role-Based Routes

Different routes for different roles:

```tsx
// Manager dashboard
export default function ManagerDashboardPage() {
  return (
    <RouteGuard 
      resource="dashboard" 
      permissions={['manager-view']}
      deniedMessage="Manager access required"
    >
      <ManagerDashboard />
    </RouteGuard>
  )
}

// Admin dashboard
export default function AdminDashboardPage() {
  return (
    <RouteGuard 
      resource="dashboard" 
      permissions={['admin-view']}
      deniedMessage="Admin access required"
    >
      <AdminDashboard />
    </RouteGuard>
  )
}
```

### Scenario 4: Feature Flags with Permissions

Combine feature flags with permissions:

```tsx
import { FEATURE_FLAGS } from '~/config/feature-flag'

export default function BetaFeaturePage() {
  // First check if feature is enabled
  if (!FEATURE_FLAGS.BETA_FEATURE_ENABLED) {
    return <Navigate to={HOME_PATH} replace />
  }

  // Then check permissions
  return (
    <RouteGuard 
      resource="beta-features" 
      permissions={['access']}
      deniedMessage="Beta feature access required"
    >
      <BetaFeatureContent />
    </RouteGuard>
  )
}
```

## Testing Route Authorization

When testing route authorization, verify:

1. **Unauthorized Access Blocked**
```tsx
it('should redirect unauthorized users', () => {
  // Mock user without permissions
  render(<ProtectedPage />)
  
  expect(screen.queryByText('Protected Content')).not.toBeInTheDocument()
  // Verify redirect happened
})
```

2. **Authorized Access Granted**
```tsx
it('should allow authorized users', () => {
  // Mock user with permissions
  render(<ProtectedPage />)
  
  expect(screen.getByText('Protected Content')).toBeInTheDocument()
})
```

3. **Toast Notification Shown**
```tsx
it('should show error toast on access denial', () => {
  // Mock unauthorized user
  render(<ProtectedPage />)
  
  expect(toast.error).toHaveBeenCalledWith(
    'You do not have permission to access this page'
  )
})
```

For detailed testing patterns, see [Testing Patterns](./testing-patterns.md).

---

## Related Documentation

- [Access Layer Component](./access-layer.md) - For UI-level permission control
- [Route Patterns](./route-patterns.md) - For route organization and structure
- [Menu Configuration](./menu-configuration.md) - For navigation permission control
- [API Integration Patterns](./api-integration-patterns.md) - For API-level authorization

---

**Note:** Always use `RouteGuard` for route-level authorization and `AccessLayer` for UI-level authorization. This provides defense in depth and ensures proper access control at all levels of the application.

