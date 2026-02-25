---
name: vastra-shadcn-ui
description: Documents shadcn/ui component usage and import patterns in the Vastra template. Use when building UI, adding components, or styling with Tailwind.
---

# Vastra shadcn/ui Components

## Import Pattern

All components are **local** in `src/components/ui/`. Import from `~/components/ui/`:

```typescript
import { Button } from '~/components/ui/button'
import { Input } from '~/components/ui/input'
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from '~/components/ui/form'
import { DataTable } from '~/components/ui/data-table'
```

## Key Components

| Category | Components |
|----------|------------|
| Forms | Button, Input, Textarea, Label, Form |
| Layout | Card, Dialog, Popover, ScrollArea, Separator, Skeleton, Table |
| Navigation | Avatar, Badge, Breadcrumb, DropdownMenu, Sidebar, Tooltip |
| Notifications | Toaster (Sonner) |

## cn() Utility

Conditional/merged class names from `~/lib/utils`:

```typescript
import { cn } from '~/lib/utils'

className={cn('flex min-h-[200px] w-full', className)}
```

## DataTable Block

```typescript
import { DataTable } from '~/components/ui/data-table'

<DataTable
  columns={columns}
  data={data}
  pagination={{ pageIndex: 0, pageSize: 10 }}
  onPaginationChange={setPagination}
  enablePagination
  loading={isLoading}
  emptyMessage="No results."
/>
```

Props: `columns`, `data`, `pagination`, `onPaginationChange`, `enablePagination`, `loading`, `emptyMessage`, `onRowClick`, `columnPinning`, `classNames`.

## Customization

- `className` prop on components
- CSS variables in `src/index.css` (`:root`, `.dark`)
- Edit component files in `src/components/ui/`

## Adding New Components

Copy from [ui.shadcn.com](https://ui.shadcn.com/docs) into `src/components/ui/`, update imports to use `~/lib/utils` and `~/components/ui/`.

## Additional Resources

See `.vastra/docs/shadcn-ui-components.md` for full component list.
