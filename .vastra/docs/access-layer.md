# Access Layer Component

A React component that provides declarative permission-based rendering control for UI elements. This component helps manage feature access and UI permissions throughout the application.

## Table of Contents
- [Overview](#overview)
- [Usage](#usage)
  - [Basic Usage](#basic-usage)
  - [Multiple Permissions](#multiple-permissions)
  - [Common Use Cases](#common-use-cases)
- [Props](#props)
- [Best Practices](#best-practices)
- [Examples](#examples)

## Overview

The AccessLayer component is a security-focused wrapper that conditionally renders its children based on user permissions. It integrates with the application's permission system to control access to specific UI elements and features.

## Usage

### Basic Usage

```tsx
import { AccessLayer } from '~/components/access-layer'

// Simple permission check
<AccessLayer resource="example" permissions={['view']}>
  <ExampleComponent />
</AccessLayer>
```

### Multiple Permissions

```tsx
// Check multiple permissions
<AccessLayer resource="example" permissions={['edit', 'delete']}>
  <ActionButtons />
</AccessLayer>
```

### Common Use Cases

1. **Protecting Action Buttons**
```tsx
<AccessLayer resource="example" permissions={['create']}>
  <Button onClick={handleCreate}>Create New</Button>
</AccessLayer>
```

2. **Protecting Form Elements**
```tsx
<AccessLayer resource="example" permissions={['edit']}>
  <form>
    <input type="text" />
    <button type="submit">Save</button>
  </form>
</AccessLayer>
```

3. **Protecting Navigation Items**
```tsx
<AccessLayer resource="admin" permissions={['access']}>
  <NavigationItem to="/admin">Admin Panel</NavigationItem>
</AccessLayer>
```

## Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `resource` | `string` | Yes | The resource/feature to check permission for |
| `permissions` | `string[]` | No | Array of permissions to check for the given resource |
| `children` | `ReactNode` | Yes | UI elements to render if permission is granted |

## Best Practices

1. **Resource Naming**
   - Use lowercase, hyphen-separated names for resources
   - Keep resource names consistent across the application
   - Example: `user-management`, `content-editor`

2. **Permission Granularity**
   - Use specific permission names that clearly indicate the action
   - Common permission names: `create`, `read`, `update`, `delete`
   - Example: `['create', 'edit']` instead of `['access']`

3. **Component Usage**
   - Place AccessLayer as close as possible to the protected content
   - Avoid nesting multiple AccessLayer components
   - Use single responsibility - one AccessLayer per logical permission group

4. **Performance Considerations**
   - Permission checks are memoized for better performance
   - Avoid unnecessary permission checks by grouping related UI elements

## Examples

### Protecting CRUD Operations

```tsx
import type { ColumnDef } from '@tanstack/react-table'
import { DataTable } from '~/components/ui/data-table'
import { Button } from '~/components/ui/button'
import { DropdownMenu } from '~/components/ui/dropdown-menu'

function ExampleList() {
  const columns: ColumnDef<Example>[] = [
    {
      accessorKey: 'name',
      header: 'Name',
    },
    {
      id: 'actions',
      cell: ({ row }) => (
        <DropdownMenu>
          <DropdownMenuTrigger asChild>
            <Button variant="ghost">Actions</Button>
          </DropdownMenuTrigger>
          <DropdownMenuContent>
            <AccessLayer resource="example" permissions={['edit']}>
              <DropdownMenuItem onClick={() => handleEdit(row.original)}>
                Edit
              </DropdownMenuItem>
            </AccessLayer>
            <AccessLayer resource="example" permissions={['delete']}>
              <DropdownMenuItem onClick={() => handleDelete(row.original)}>
                Delete
              </DropdownMenuItem>
            </AccessLayer>
          </DropdownMenuContent>
        </DropdownMenu>
      ),
    },
  ]

  return (
    <div>
      <AccessLayer resource="example" permissions={['create']}>
        <Button onClick={handleCreate}>Create New</Button>
      </AccessLayer>

      <DataTable
        columns={columns}
        data={items}
        enablePagination
        pagination={{
          pageSize: 10,
          pageIndex: 0,
        }}
      />
    </div>
  )
}
```

### Protecting Routes/Pages

```tsx
function AdminPage() {
  return (
    <AccessLayer resource="admin" permissions={['access']}>
      <div>
        <h1>Admin Dashboard</h1>
        <AdminControls />
      </div>
    </AccessLayer>
  )
}
```

### Protecting Form Fields

```tsx
function UserForm() {
  return (
    <form>
      <input name="name" type="text" />
      
      <AccessLayer resource="user" permissions={['manage-roles']}>
        <select name="role">
          <option value="user">User</option>
          <option value="admin">Admin</option>
        </select>
      </AccessLayer>

      <AccessLayer resource="user" permissions={['edit']}>
        <button type="submit">Save Changes</button>
      </AccessLayer>
    </form>
  )
}
``` 