# Component Patterns and Code Style Guide

This document outlines the standardized patterns and code style guidelines for React components in the `~/components` directory.

## Table of Contents
- [Component Placement Guidelines](#component-placement-guidelines)
- [File Organization](#file-organization)
- [Component Structure](#component-structure)
- [TypeScript and Types](#typescript-and-types)
- [Import Organization](#import-organization)
- [Documentation](#documentation)
- [Styling](#styling)
- [Best Practices](#best-practices)

## Component Placement Guidelines

When creating new components, it's crucial to place them in the appropriate location based on their scope and usage:

### Global Components (`~/components/`)
Components in this directory should be:
- Reusable across multiple features
- Used throughout the application
- Generic and configurable through props
- Can contain global application logic (auth, routing, layouts, etc.)

Examples from our codebase:
- `page-loader.tsx`: Used across different pages for loading states
- `app-sidebar.tsx`: Main navigation component used in the app layout
- `nav-user.tsx`: User navigation component used in multiple sections
- `access-layer.tsx`: Permission checking used across features
- `authentication-layer.tsx`: Global auth protection for routes

Note: The presence of logic (like auth, permissions, etc.) doesn't automatically make a component feature-specific. If the logic is needed globally or across multiple features, the component belongs in `~/components/`.

### Feature-Specific Components (`~/features/{feature-name}/components/`)
Components that are:
- Specific to a single feature's business logic
- Only used within their feature scope
- Tightly coupled with feature-specific requirements
- Implement feature-specific business rules or workflows

Note: A feature-specific component might occasionally be used by other features, but if its main purpose and business logic are primarily tied to its original feature, it should remain in that feature's components folder. For example:
- A `ProductCard` in `~/features/products/components/` might be used in the wishlist feature
- An `OrderSummary` in `~/features/orders/components/` might be used in the checkout feature
- A `UserAvatar` in `~/features/users/components/` might be used in the messaging feature

The key is not where the component is used, but rather where its core business logic and primary purpose belong.

Example structure:
```
src/
  features/
    dashboard/
      components/
        dashboard-stats.tsx    # Only used in dashboard
        metric-card.tsx       # Dashboard-specific card
    examples/
      components/
        example-list.tsx      # Specific to examples feature
        example-detail.tsx    # Only used in example details
```

### Decision Guidelines
When creating a new component, ask these questions in order:

1. Is this component part of the application's core functionality?
   - Yes (layouts, navigation, auth) → `~/components/`
   - No → Continue to next question

2. What feature owns this component's primary business logic?
   - If the component's main purpose and business rules clearly belong to a specific feature → Place in that feature's folder, even if other features might use it
   - If the component is truly generic or serves multiple features equally → Consider `~/components/`

3. Does it contain logic?
   - Yes → Ask: What kind of logic is it?
     - Feature-specific business logic (e.g., order processing, product calculations) → Feature folder
     - Global application logic (e.g., auth, permissions) → `~/components/`
   - No → Continue to next question

4. Is it a purely presentational component?
   - If it's specific to your feature's UI → Feature folder
   - If it's a generic UI component used everywhere → `~/components/`

Remember: The key factor is not just where a component is used, but where its core purpose and business logic belong. A feature-specific component can be used by other features while still remaining in its original feature folder if that's where its primary logic belongs.

Examples of Global vs Feature-Specific Logic:

**Global Logic (→ `~/components/`):**
- Authentication & Authorization
- Route protection
- Layout structure
- Navigation
- Permission checking
- Global state management UI
- Core application features

**Feature-Specific Logic (→ `~/features/{feature}/components/`):**
- Business workflows
- Feature-specific forms
- Domain-specific calculations
- Feature-specific state management
- Feature-specific validations
- Feature-specific business rules

## File Organization
- Use kebab-case for component file names (e.g., `app-sidebar.tsx`, `page-loader.tsx`)
- Each component should be in its own file
- Group related components in subdirectories when needed
- Keep component files focused and single-responsibility

## Component Structure

### Basic Component Template
```tsx
'use client' // Only if component uses client-side features

import type { FC, ReactNode } from 'react'
import { useState } from 'react'

interface ComponentNameProps {
  /** Prop description */
  propName: PropType
}

/**
 * ComponentName is a component that [clear description of what it does and how it's used].
 * It [additional context about behavior, important interactions, or key functionality].
 */
export const ComponentName: FC<ComponentNameProps> = ({ propName }) => {
  return <div>{propName}</div>
}

export default ComponentName
```

### Component Naming
- Use PascalCase for component names
- Use descriptive, clear names that indicate purpose
- Prefix with feature name if component is feature-specific

## TypeScript and Types

### Interface Definitions
```tsx
interface ComponentProps {
  /** Description of the prop */
  children: ReactNode
  /** Description of optional prop */
  className?: string
}
```

### Type Imports
```tsx
import type { FC, ReactNode, UIEvent } from 'react'
import type { SidebarNavigationObject } from '~/types/navigation'
```

## Import Organization

1. Type imports
2. React/framework imports
3. UI component library imports
4. Third-party library imports
5. Internal imports (with `~` alias)
6. Local component imports
7. Asset imports

Example:
```tsx
// Type imports
import type { FC, ReactNode } from 'react'

// React/framework imports
import { useState, useCallback } from 'react'

// UI component library imports
import { Button } from '~/components/ui/button'

// Third-party library imports
import { ChevronRight } from 'lucide-react'

// Internal imports
import { useAuth } from '~/hooks/use-auth'

// Local component imports
import { SubComponent } from './sub-component'

// Asset imports
import logo from '~/assets/logo.webp'
```

## Documentation

### Component Documentation
```tsx
/**
 * ComponentName is a component that [clear description of what it does].
 * It [additional context about behavior or important functionality].
 */
```

The component documentation should:
- Clearly state what the component does
- Explain how it's used
- Describe important behaviors or interactions
- Avoid listing features as bullet points
- Be concise but comprehensive

### Props Documentation
```tsx
interface Props {
  /** Description of what this prop does and how it affects the component */
  propName: PropType
  /** Optional prop description with default value if applicable */
  optionalProp?: string
}
```

## Styling

### Tailwind Classes
- Use consistent class ordering
- Group related classes together
- Use descriptive custom classes when needed
- Utilize the `cn()` utility for conditional classes by importing from `~/lib/utils`

Example:
```tsx
className={cn(
  'flex min-h-[200px] w-full',
  'flex-col items-center justify-center',
  'gap-4',
  className
)}
```

## Best Practices

### State Management
- Use hooks for complex state logic
- Keep state as local as possible
- Use callbacks for event handlers
- Memoize values when needed

Example:
```tsx
const [state, setState] = useState(initial)
const handleEvent = useCallback((event) => {
  // Handle event
}, [dependencies])
```

### Performance
- Use proper dependency arrays in hooks
- Avoid unnecessary re-renders
- Implement proper cleanup in useEffect
- Use proper event handlers

### Error Handling
- Implement proper error boundaries
- Handle edge cases
- Provide fallback states
- Use proper type checking

### Accessibility
- Use semantic HTML elements
- Implement proper ARIA attributes
- Support keyboard navigation
- Ensure proper color contrast

### Testing Considerations
- Write components with testability in mind
- Use data-testid for test selectors
- Keep components pure when possible
- Avoid complex inline logic

## Examples from Codebase

### Basic Component
```tsx
import type { FC } from 'react'
import { cn } from '~/lib/utils'

interface PageLoaderProps {
  /** Optional className for custom styling */
  className?: string
  /** Optional loading text to display */
  text?: string
}

/**
 * PageLoader is a component that displays a loading indicator with optional text.
 * It provides visual feedback during page-level loading states and transitions.
 */
export const PageLoader: FC<PageLoaderProps> = ({
  className,
  text = 'Loading...',
}) => {
  return (
    <div className={cn('flex min-h-[200px] w-full', className)}>
      {text}
    </div>
  )
}
```

### Complex Component
```tsx
import type { FC } from 'react'
import { useState, useCallback } from 'react'

interface NavGroupProps {
  /** Array of navigation items to be rendered */
  navigations: NavigationItem[]
  /** Optional group title for the navigation section */
  title?: string
}

/**
 * NavGroup is a component that renders a group of navigation items in the sidebar.
 * It handles both expanded and collapsed states, supports nested navigation,
 * and provides mobile-responsive behavior with proper active state tracking.
 */
export const NavGroup: FC<NavGroupProps> = ({ navigations, title }) => {
  const [isOpen, setIsOpen] = useState(false)
  
  const handleToggle = useCallback(() => {
    setIsOpen(prev => !prev)
  }, [])

  return (
    <div>
      {/* Component implementation */}
    </div>
  )
}
``` 