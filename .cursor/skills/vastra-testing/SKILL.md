---
name: vastra-testing
description: Documents testing patterns with Vitest, React Testing Library, and MSW in the Vastra template. Use when writing tests, mocking APIs, or testing components and hooks.
---

# Vastra Testing Patterns

## Stack

- **Vitest** — test runner
- **React Testing Library** — component testing
- **@testing-library/user-event** — user interactions
- **MSW** — API mocking

## Directory Structure

Tests mirror source in `src/__tests__/`:

```
__tests__/
├── setup.ts
├── utils/test-utils.tsx
├── components/
├── features/<feature>/
├── hooks/
├── lib/
└── stores/
```

## Naming

- Files: `component-name.test.tsx`, `use-hook.test.ts`
- Suites: `describe('component-name', () => {})`
- Cases: `it('should do something specific', () => {})`

## Common Patterns

### Component
```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

describe('ComponentName', () => {
  it('should render', () => {
    render(<ComponentName />)
    expect(screen.getByRole('button')).toBeInTheDocument()
  })

  it('should handle click', async () => {
    const user = userEvent.setup()
    render(<ComponentName />)
    await user.click(screen.getByRole('button'))
    expect(screen.getByText('Clicked')).toBeInTheDocument()
  })
})
```

### Hook
```typescript
import { renderHook, act } from '@testing-library/react'

describe('useCustomHook', () => {
  it('should update state', () => {
    const { result } = renderHook(() => useCustomHook())
    act(() => result.current.someAction())
    expect(result.current.value).toBe(expected)
  })
})
```

### API with MSW
```typescript
import { rest } from 'msw'
import { server } from '../mocks/server'

server.use(
  rest.get('/api/data', (req, res, ctx) => res(ctx.json({ data: 'test' })))
)
```

### Router
Import from `react-router` (v7), wrap with `BrowserRouter` when needed.

### Access Control
Mock `AccessLayer` and `useAuthStore` for permission-dependent components.

## Additional Resources

See `.vastra/docs/testing-patterns.md` for full patterns.
