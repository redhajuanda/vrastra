---
name: vastra-project-structure
description: Documents folder organization, path aliasing, and placement rules for the Vastra Vite template. Use when deciding where to put new files, organizing features, or understanding src/ directory structure.
---

# Vastra Project Structure

## Path Alias

Use `~/*` for `src/*`:

```typescript
import { PageContainer } from '~/components/page-container'
import { useAuth } from '~/hooks/use-auth'
import type { User } from '~/types/user'
```

## Placement Rules

### features/
- Feature modules (dashboard, examples, etc.)
- Each feature may have: `components/`, `hooks/`, `stores/`, `types/`, `api/`
- **Feature-specific** logic stays in the feature folder
- **Shared/global** logic goes in top-level folders

### components/
- Shared UI components used across multiple features
- Layouts, navigation, auth-related components

### lib/
- Utilities, fetchers, helpers
- **Shared API**: `lib/api/<domain>/` — used across features
- **Feature API**: `features/<feature>/api/<domain>/` — feature-scoped only

### hooks/, stores/, types/
- Top-level: global/shared only
- Feature-level: `features/<feature>/hooks/`, `stores/`, `types/`

### config/
- Paths, menu, constants, env vars, feature flags

### routes/
- Route definitions and page components
- Each route folder: `index.ts` (config) + `page.tsx` (implementation)

## API Module Placement

| Location | When to Use |
|----------|-------------|
| `lib/api/<domain>/` | Used across multiple features, core app functionality |
| `features/<feature>/api/<domain>/` | Single-feature only, feature-specific business logic |

## Additional Resources

See `.vastra/docs/project-structure.md` for full structure.
