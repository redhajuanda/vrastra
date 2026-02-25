---
name: vastra-component-patterns
description: Documents React component placement, structure, naming, and code style for the Vastra template. Use when creating components, deciding global vs feature-specific placement, or following component conventions.
---

# Vastra Component Patterns

## Placement: Global vs Feature-Specific

### Global (`~/components/`)
- Reusable across multiple features
- Generic, configurable via props
- Global logic: auth, routing, layouts, permissions

### Feature-Specific (`~/features/<feature>/components/`)
- Single feature's business logic
- Primary purpose tied to that feature
- May be used by other features, but core logic belongs to owning feature

### Decision Flow
1. Core functionality (layouts, nav, auth)? → `~/components/`
2. What feature owns this component's business logic? → That feature's folder
3. Generic UI used everywhere? → `~/components/`

## File Organization

- **Naming**: kebab-case (e.g., `app-sidebar.tsx`, `page-loader.tsx`)
- One component per file
- Use `~` alias for imports

## Component Template

```tsx
import type { FC, ReactNode } from 'react'

interface ComponentNameProps {
  /** Prop description */
  propName: PropType
}

/**
 * ComponentName [clear description of what it does and how it's used].
 */
export const ComponentName: FC<ComponentNameProps> = ({ propName }) => {
  return <div>{propName}</div>
}
```

## Import Order

1. Type imports
2. React/framework
3. UI components (`~/components/ui/`)
4. Third-party
5. Internal (`~` alias)
6. Local imports
7. Assets

## Styling

Use `cn()` from `~/lib/utils` for conditional classes:

```tsx
import { cn } from '~/lib/utils'

className={cn('flex min-h-[200px] w-full', className)}
```

## Additional Resources

See `.vastra/docs/component-patterns.md` for full patterns.
