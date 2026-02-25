# shadcn/ui Component Library

This document provides a guide to using the local shadcn/ui components in this project. All components live in `src/components/ui/` and are imported using the `~/components/ui/` path alias.

## Table of Contents
- [Overview](#overview)
- [Import Pattern](#import-pattern)
- [Available Components](#available-components)
  - [Base Components](#base-components)
  - [Block Components](#block-components)
- [The `cn()` Utility](#the-cn-utility)
- [Best Practices](#best-practices)
- [Customization](#customization)

## Overview

All UI components are local shadcn/ui components — they live directly in the repository at `src/components/ui/`. They are built on top of [Radix UI](https://www.radix-ui.com/) primitives and styled with Tailwind CSS. Component APIs follow the standard [shadcn/ui documentation](https://ui.shadcn.com/docs).

## Import Pattern

Always import components from their specific `~/components/ui/` path:

```typescript
import { Button } from '~/components/ui/button'
import { Input } from '~/components/ui/input'
import { DataTable } from '~/components/ui/data-table'
```

## Available Components

### Base Components

#### Forms & Inputs
- **Button** - `import { Button } from '~/components/ui/button'`
- **Input** - `import { Input } from '~/components/ui/input'`
- **Textarea** - `import { Textarea } from '~/components/ui/textarea'`
- **Label** - `import { Label } from '~/components/ui/label'`
- **Form** - `import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from '~/components/ui/form'`

#### Layout & Structure
- **Card** - `import { Card, CardHeader, CardTitle, CardContent, CardFooter } from '~/components/ui/card'`
- **Collapsible** - `import { Collapsible, CollapsibleTrigger, CollapsibleContent } from '~/components/ui/collapsible'`
- **Dialog** - `import { Dialog, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter } from '~/components/ui/dialog'`
- **Popover** - `import { Popover, PopoverTrigger, PopoverContent } from '~/components/ui/popover'`
- **Scroll Area** - `import { ScrollArea, ScrollBar } from '~/components/ui/scroll-area'`
- **Separator** - `import { Separator } from '~/components/ui/separator'`
- **Skeleton** - `import { Skeleton } from '~/components/ui/skeleton'`
- **Table** - `import { Table, TableHeader, TableBody, TableRow, TableHead, TableCell } from '~/components/ui/table'`

#### Navigation & Menus
- **Avatar** - `import { Avatar, AvatarImage, AvatarFallback } from '~/components/ui/avatar'`
- **Badge** - `import { Badge } from '~/components/ui/badge'`
- **Breadcrumb** - `import { Breadcrumb, BreadcrumbList, BreadcrumbItem, BreadcrumbLink, BreadcrumbPage, BreadcrumbSeparator } from '~/components/ui/breadcrumb'`
- **Dropdown Menu** - `import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem, DropdownMenuLabel, DropdownMenuSeparator } from '~/components/ui/dropdown-menu'`
- **Sidebar** - `import { Sidebar, SidebarProvider, SidebarTrigger, SidebarInset, ... } from '~/components/ui/sidebar'`
- **Tooltip** - `import { Tooltip, TooltipTrigger, TooltipContent, TooltipProvider } from '~/components/ui/tooltip'`

#### Notifications
- **Toaster (Sonner)** - `import { Toaster } from '~/components/ui/sonner'`

### Block Components

#### Data Table
```typescript
import { DataTable } from '~/components/ui/data-table'
```

**Props:**
| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `columns` | `ColumnDef[]` | - | Array of column definitions using TanStack Table ColumnDef |
| `data` | `object[]` | - | Array of data objects to display |
| `pagination` | `{ pageIndex: number; pageSize: number }` | - | Current pagination state |
| `onPaginationChange` | `(pagination) => void` | - | Callback when pagination changes |
| `enablePagination` | `boolean` | `false` | Show previous/next pagination controls |
| `columnPinning` | `{ left?: string[]; right?: string[] }` | - | Pin columns to left or right |
| `onRowClick` | `(row: { original: TData }) => void` | - | Callback when a row is clicked |
| `loading` | `boolean` | `false` | Show skeleton loading rows |
| `emptyMessage` | `string` | `'No results.'` | Message when data is empty |
| `classNames` | `DataTableClassNames` | - | Custom class names for table parts |

**DataTableClassNames:**
```typescript
interface DataTableClassNames {
  table?: string
  header?: string
  headerRow?: string
  headerCell?: string
  body?: string
  row?: string
  cell?: string
}
```

## The `cn()` Utility

Use the `cn()` utility for conditional class names. Import from `~/lib/utils`:

```typescript
import { cn } from '~/lib/utils'

className={cn('flex min-h-[200px] w-full', className)}
```

## Best Practices

1. **Import Pattern**: Always use `~/components/ui/` path alias, never relative paths
2. **Styling**: Use `className` prop with `cn()` for conditional or additional styles
3. **Form Integration**: Use `Form`, `FormField`, `FormItem`, `FormLabel`, `FormControl`, `FormMessage` with react-hook-form
4. **Adding new components**: Add new shadcn/ui components to `src/components/ui/` following the existing patterns

## Customization

Components can be customized through:
1. Tailwind CSS classes via the `className` prop
2. CSS variables in `src/index.css` (theme tokens like `--primary`, `--background`, etc.)
3. Editing the component file directly in `src/components/ui/`

For theme customization, edit the CSS variables in `src/index.css` under `:root` (light mode) and `.dark` (dark mode).

---

For full component API details, refer to the [shadcn/ui documentation](https://ui.shadcn.com/docs).
