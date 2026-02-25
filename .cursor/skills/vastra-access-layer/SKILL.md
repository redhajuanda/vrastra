---
name: vastra-access-layer
description: Documents AccessLayer for permission-based UI rendering in the Vastra template. Use when hiding/showing buttons, forms, or UI elements based on user permissions.
---

# Vastra Access Layer

## Purpose

AccessLayer conditionally renders children based on user permissions. Use for **UI-level** control (buttons, menus, form fields). For **route-level** protection, use RouteGuard.

## Basic Usage

```tsx
import { AccessLayer } from '~/components/access-layer'

<AccessLayer resource="example" permissions={['create']}>
  <Button onClick={handleCreate}>Create New</Button>
</AccessLayer>
```

## Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `resource` | string | Yes | Resource identifier |
| `permissions` | string[] | No | Permissions to check |
| `children` | ReactNode | Yes | Content to render if granted |

## Common Use Cases

**Action buttons:**
```tsx
<AccessLayer resource="example" permissions={['create']}>
  <Button>Create New</Button>
</AccessLayer>
```

**CRUD actions in dropdown:**
```tsx
<AccessLayer resource="example" permissions={['edit']}>
  <DropdownMenuItem onClick={handleEdit}>Edit</DropdownMenuItem>
</AccessLayer>
<AccessLayer resource="example" permissions={['delete']}>
  <DropdownMenuItem onClick={handleDelete}>Delete</DropdownMenuItem>
</AccessLayer>
```

**Form fields:**
```tsx
<AccessLayer resource="user" permissions={['manage-roles']}>
  <select name="role">...</select>
</AccessLayer>
```

## Best Practices

- **Resource naming**: lowercase, hyphen-separated (e.g., `user-management`)
- **Permission granularity**: Use specific names (`create`, `edit`, `delete`)
- **Placement**: As close as possible to protected content
- **Single responsibility**: One AccessLayer per logical permission group

## Additional Resources

See `.vastra/docs/access-layer.md` for full patterns.
