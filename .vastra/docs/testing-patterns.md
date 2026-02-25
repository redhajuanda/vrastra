# Testing Patterns

This document outlines the standardized testing patterns and best practices for the project. It provides comprehensive guidelines for writing tests, from unit tests to integration tests, ensuring consistency and maintainability across the codebase.

## Table of Contents
- [Overview](#overview)
- [Testing Philosophy](#testing-philosophy)
- [Testing Stack](#testing-stack)
- [Directory Structure](#directory-structure)
- [Test Categories](#test-categories)
- [Testing Guidelines](#testing-guidelines)
- [Common Patterns](#common-patterns)
- [Best Practices](#best-practices)
- [Related Documentation](#related-documentation)

## Overview

The project implements a comprehensive testing strategy that combines:
- Unit tests for individual components, hooks, and utilities
- Integration tests for feature workflows
- API mocking for consistent test behavior
- Accessibility testing for UI components
- Coverage requirements for code quality

## Testing Philosophy

Our testing approach follows these core principles:

1. **Test Behavior, Not Implementation**
   - Focus on what the code does, not how it does it
   - Write tests that remain valid after refactoring
   - Test from the user's perspective when possible

2. **Maintainable Tests**
   - Keep tests simple and readable
   - Follow DRY principles in test utilities
   - Maintain clear test descriptions
   - Use consistent patterns across the codebase

3. **Meaningful Coverage**
   - Focus on critical paths and edge cases
   - Don't test implementation details
   - Ensure high-value features are well-tested
   - Balance coverage with maintenance cost

4. **Reliable Tests**
   - Avoid flaky tests
   - Properly handle async operations
   - Clean up after each test
   - Isolate tests from external dependencies

## Testing Stack

The project uses the following testing tools:

### 1. Core Testing Framework
- **Vitest**
  - Native Vite test runner with Jest compatibility
  - Fast HMR for test files
  - Native ESM support
  - TypeScript support out of the box
  - Watch mode with smart file tracking
  - Snapshot testing support
  - Code coverage via v8
  - Concurrent test execution
  - UI mode for test visualization

### 2. Component Testing
- **React Testing Library**
  - User-centric testing approach
  - Encourages testing behavior over implementation
  - Built-in async utilities
  - Powerful querying capabilities
  - Accessibility-focused selectors

- **@testing-library/jest-dom**
  - Custom DOM element matchers
  - Improved assertion readability
  - DOM-specific assertions

- **@testing-library/user-event**
  - Simulates real user interactions
  - More realistic event simulation than fireEvent
  - Handles complex user interactions
  - Proper event ordering

### 3. API Mocking
- **MSW** (Mock Service Worker)
  - Request interception at network level
  - REST and GraphQL support
  - Runtime request handling
  - Realistic API simulation
  - Seamless integration with testing environment
  - Response mocking with contexts
  - Network error simulation

### 4. Test Environment
- **jsdom**
  - Browser-like environment in Node.js
  - DOM and HTML API simulation
  - Window and Document object support

### 5. Coverage Tools
- **@vitest/coverage-v8**
  - Native V8 coverage collection
  - Accurate coverage reporting
  - Branch coverage support
  - HTML report generation
  - Coverage thresholds configuration
  - Exclusion patterns support

## Directory Structure

Tests follow a mirror structure of the source code:

```
src/
├── __tests__/              # Root test directory
│   ├── setup.ts           # Global test setup
│   ├── utils/             # Test utilities
│   │   └── test-utils.tsx # Common test helpers
│   ├── components/        # Global component tests
│   ├── features/         # Feature-specific tests
│   │   ├── dashboard/
│   │   ├── examples/
│   │   └── pokedex/
│   ├── hooks/            # Hook tests
│   ├── lib/             # Utility tests
│   └── stores/          # Store tests
├── components/
├── features/
└── ...
```

Key points:
- Tests are co-located with source code in __tests__ directories
- Feature tests include all test types for that feature
- Test files use snake-case naming: `component-name.test.tsx`
- Utilities are centralized in __tests__/utils
- Global setup in __tests__/setup.ts

### Naming Conventions
- Test files: `component-name.test.tsx` or `component-name.test.ts`
  ```
  # Component test
  button.tsx → button.test.tsx
  
  # Hook test
  use-auth.ts → use-auth.test.ts
  
  # Utility test
  string-utils.ts → string-utils.test.ts
  ```

- Test suites: Follow the same naming as the file/component being tested
  ```typescript
  // button.test.tsx
  describe('button', () => {
    // test cases
  })

  // use-auth.test.ts
  describe('use-auth', () => {
    // test cases
  })
  ```

- Test cases: Use descriptive names that explain the behavior
  ```typescript
  it('should display loading state while fetching data', () => {})
  it('should show error message when api call fails', () => {})
  it('should update user preferences after saving', () => {})
  ```

- Test utilities: Follow snake-case pattern
  ```typescript
  // test-utils/
  render-with-providers.ts
  mock-user-data.ts
  setup-test-store.ts
  ```

## Test Categories

### 1. Component Tests
- Unit tests for individual components
- Integration tests for component interactions
- Accessibility tests
- Snapshot tests (when appropriate)

### 2. Hook Tests
- Custom hook behavior
- Hook interactions with context
- Error handling
- Side effects

### 3. Store Tests
- State management
- Actions and mutations
- Selectors
- Store interactions

### 4. API Integration Tests
- API client functionality
- Request/response handling
- Error scenarios
- Data transformation

### 5. Feature Integration Tests
- End-to-end feature workflows
- Complex interactions
- State management integration
- API integration

## Testing Guidelines

### General Guidelines
1. **Test Organization**
   - Group related tests using describe blocks
   - Use clear test descriptions
   - Follow the Arrange-Act-Assert pattern
   - Keep tests focused and atomic

2. **Naming Conventions**
   - Test files: `component-name.test.tsx` or `component-name.test.ts`
   - Test suites: describe('component-name', () => {})
   - Test cases: it('should do something specific', () => {})

3. **Setup and Cleanup**
   - Use beforeEach/afterEach for common setup
   - Clean up after tests
   - Reset mocks between tests
   - Clear stores and caches

4. **Assertions**
   - Use explicit assertions
   - Test one thing per test case
   - Use appropriate matchers
   - Write meaningful error messages

### Naming Conventions
- Test files: `component-name.test.tsx` or `component-name.test.ts`
  ```
  # Component test
  button.tsx → button.test.tsx
  
  # Hook test
  use-auth.ts → use-auth.test.ts
  
  # Utility test
  string-utils.ts → string-utils.test.ts
  ```

- Test suites: Follow the same naming as the file/component being tested
  ```typescript
  // button.test.tsx
  describe('button', () => {
    // test cases
  })

  // use-auth.test.ts
  describe('use-auth', () => {
    // test cases
  })
  ```

- Test cases: Use descriptive names that explain the behavior
  ```typescript
  it('should display loading state while fetching data', () => {})
  it('should show error message when api call fails', () => {})
  it('should update user preferences after saving', () => {})
  ```

- Test utilities: Follow the same snake-case pattern
  ```typescript
  // test-utils/
  render-with-providers.ts
  mock-user-data.ts
  setup-test-store.ts
  ```

## Common Patterns

### Component Testing Pattern
```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ComponentName } from './ComponentName'

describe('ComponentName', () => {
  it('should render successfully', () => {
    render(<ComponentName />)
    expect(screen.getByRole('button')).toBeInTheDocument()
  })

  it('should handle user interaction', async () => {
    const user = userEvent.setup()
    render(<ComponentName />)
    await user.click(screen.getByRole('button'))
    expect(screen.getByText('Clicked')).toBeInTheDocument()
  })
})
```

### Hook Testing Pattern
```typescript
import { renderHook, act } from '@testing-library/react'
import { useCustomHook } from './useCustomHook'

describe('useCustomHook', () => {
  it('should handle state changes', () => {
    const { result } = renderHook(() => useCustomHook())
    act(() => {
      result.current.someAction()
    })
    expect(result.current.value).toBe(expectedValue)
  })
})
```

### Store Testing Pattern
```typescript
import { useStore } from './store'

describe('Store', () => {
  beforeEach(() => {
    useStore.setState({}, true) // Reset store
  })

  it('should update state', () => {
    useStore.setState({ value: 'new' })
    expect(useStore.getState().value).toBe('new')
  })
})
```

### API Testing Pattern
```typescript
import { rest } from 'msw'
import { server } from '../mocks/server'
import { fetchData } from './api'

describe('API', () => {
  it('should handle successful response', async () => {
    server.use(
      rest.get('/api/data', (req, res, ctx) => {
        return res(ctx.json({ data: 'test' }))
      })
    )
    const result = await fetchData()
    expect(result).toEqual({ data: 'test' })
  })
})
```

### Store Testing Pattern with Persistence
```typescript
import { useStore } from './store'

describe('Store with Persistence', () => {
  beforeEach(() => {
    // Clear storage and reset store
    localStorage.clear()
    useStore.setState({}, true)
  })

  it('should persist state changes', () => {
    // Set initial state
    useStore.setState({ value: 'test' })

    // Create new store instance
    const newStore = useStore.getState()
    expect(newStore.value).toBe('test')
  })

  it('should handle storage errors', () => {
    // Mock storage error
    const mockSetItem = vi.spyOn(Storage.prototype, 'setItem')
    mockSetItem.mockImplementationOnce(() => {
      throw new Error('Storage error')
    })

    // Store should still update even if storage fails
    useStore.setState({ value: 'test' })
    expect(useStore.getState().value).toBe('test')
  })

  it('should handle corrupted storage data', () => {
    // Set invalid data in storage
    localStorage.setItem('store-key', 'invalid-data')

    // Store should initialize with default values
    expect(useStore.getState()).toEqual(defaultState)
  })
})
```

### Testing with MSW and React Query
```typescript
import { rest } from 'msw'
import { server } from '../mocks/server'
import { renderWithProviders } from '../test-utils'
import { useQuery } from '@tanstack/react-query'

describe('Data Fetching', () => {
  it('should handle successful response', async () => {
    // Mock API response
    server.use(
      rest.get('/api/data', (req, res, ctx) => {
        return res(ctx.json({ data: 'test' }))
      })
    )

    // Render with React Query provider
    const { result } = renderHook(
      () => useQuery({ queryKey: ['data'], queryFn: fetchData }),
      { wrapper: QueryClientProvider }
    )

    // Wait for data
    await waitFor(() => {
      expect(result.current.isSuccess).toBe(true)
    })

    expect(result.current.data).toEqual({ data: 'test' })
  })

  it('should handle error response', async () => {
    // Mock API error
    server.use(
      rest.get('/api/data', (req, res, ctx) => {
        return res(ctx.status(500))
      })
    )

    const { result } = renderHook(
      () => useQuery({ queryKey: ['data'], queryFn: fetchData }),
      { wrapper: QueryClientProvider }
    )

    await waitFor(() => {
      expect(result.current.isError).toBe(true)
    })
  })
})
```

### Testing Modal Interactions
```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Modal } from './Modal'

describe('Modal', () => {
  it('should handle open/close', async () => {
    const user = userEvent.setup()
    const onClose = vi.fn()

    render(<Modal isOpen onClose={onClose} />)

    // Test modal content
    expect(screen.getByRole('dialog')).toBeInTheDocument()

    // Test close button
    await user.click(screen.getByRole('button', { name: /close/i }))
    expect(onClose).toHaveBeenCalled()

    // Test escape key
    await user.keyboard('{Escape}')
    expect(onClose).toHaveBeenCalledTimes(2)

    // Test click outside
    await user.click(document.body)
    expect(onClose).toHaveBeenCalledTimes(3)
  })

  it('should trap focus', async () => {
    const user = userEvent.setup()

    render(
      <Modal isOpen onClose={vi.fn()}>
        <button>First</button>
        <button>Second</button>
        <button>Last</button>
      </Modal>
    )

    // Focus should start on first focusable element
    expect(screen.getByRole('button', { name: 'First' })).toHaveFocus()

    // Tab should cycle through focusable elements
    await user.tab()
    expect(screen.getByRole('button', { name: 'Second' })).toHaveFocus()

    await user.tab()
    expect(screen.getByRole('button', { name: 'Last' })).toHaveFocus()

    // Tab should cycle back to first element
    await user.tab()
    expect(screen.getByRole('button', { name: 'First' })).toHaveFocus()
  })
})
```

### Testing Form Validation
```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { Form } from './Form'

describe('Form', () => {
  it('should validate required fields', async () => {
    const user = userEvent.setup()
    const onSubmit = vi.fn()

    render(<Form onSubmit={onSubmit} />)

    // Try to submit empty form
    await user.click(screen.getByRole('button', { name: /submit/i }))
    expect(screen.getByText('Name is required')).toBeInTheDocument()
    expect(onSubmit).not.toHaveBeenCalled()

    // Fill required field
    await user.type(screen.getByLabelText('Name'), 'John')
    await user.click(screen.getByRole('button', { name: /submit/i }))
    expect(screen.queryByText('Name is required')).not.toBeInTheDocument()
    expect(onSubmit).toHaveBeenCalledWith({ name: 'John' })
  })

  it('should validate email format', async () => {
    const user = userEvent.setup()
    const onSubmit = vi.fn()

    render(<Form onSubmit={onSubmit} />)

    // Enter invalid email
    await user.type(screen.getByLabelText('Email'), 'invalid')
    await user.click(screen.getByRole('button', { name: /submit/i }))
    expect(screen.getByText('Invalid email format')).toBeInTheDocument()
    expect(onSubmit).not.toHaveBeenCalled()

    // Enter valid email
    await user.clear(screen.getByLabelText('Email'))
    await user.type(screen.getByLabelText('Email'), 'test@example.com')
    await user.click(screen.getByRole('button', { name: /submit/i }))
    expect(screen.queryByText('Invalid email format')).not.toBeInTheDocument()
    expect(onSubmit).toHaveBeenCalledWith({ email: 'test@example.com' })
  })
})
```

### Testing with Debounce
```typescript
import { renderHook, act } from '@testing-library/react'
import { useDebounce } from './useDebounce'

describe('useDebounce', () => {
  beforeEach(() => {
    vi.useFakeTimers()
  })

  afterEach(() => {
    vi.useRealTimers()
  })

  it('should debounce value updates', () => {
    const { result, rerender } = renderHook(
      ({ value, delay }) => useDebounce(value, delay),
      {
        initialProps: { value: 'initial', delay: 500 },
      }
    )

    // Initial value should be set immediately
    expect(result.current).toBe('initial')

    // Update value
    rerender({ value: 'updated', delay: 500 })

    // Value should not be updated yet
    expect(result.current).toBe('initial')

    // Fast-forward time
    act(() => {
      vi.advanceTimersByTime(500)
    })

    // Value should be updated after delay
    expect(result.current).toBe('updated')
  })
})
```

### Component Testing Pattern with Router
```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { BrowserRouter } from 'react-router'
import { ComponentName } from './ComponentName'

describe('ComponentName', () => {
  it('should handle navigation', () => {
    render(
      <BrowserRouter>
        <ComponentName />
      </BrowserRouter>
    )
    expect(screen.getByRole('link')).toHaveAttribute('href', '/expected-path')
  })
})
```

### Component Testing with Access Control
```typescript
import { render, screen } from '@testing-library/react'
import { AccessLayer } from '~/components/access-layer'
import { useAuthStore } from '~/stores/auth-store'

// Mock the AccessLayer for simpler testing
vi.mock('~/components/access-layer', () => ({
  AccessLayer: ({ children }: { children: React.ReactNode }) => <>{children}</>,
}))

// Mock the auth store
vi.mock('~/stores/auth-store', () => ({
  useAuthStore: {
    getState: vi.fn(),
  },
}))

describe('ComponentWithAccess', () => {
  const mockResources = [
    {
      id: '1',
      name: 'example',
      type: 'feature',
      actions: ['view', 'edit', 'delete'],
    },
  ]

  beforeEach(() => {
    vi.clearAllMocks()
    vi.mocked(useAuthStore.getState).mockReturnValue({
      resources: mockResources,
      isAuthenticated: true,
      setIsAuthenticated: vi.fn(),
      setResources: vi.fn(),
      clearAuth: vi.fn(),
    })
  })

  it('should render protected content when access is granted', () => {
    render(<ComponentWithAccess />)
    expect(screen.getByText('Protected Content')).toBeInTheDocument()
  })
})
```

### Testing with React Router
When testing components that use React Router features:

1. **Import from react-router**
   - Always import routing components from 'react-router' (React Router v7)
   - This workspace uses React Router v7, so imports should come from 'react-router', not 'react-router-dom'
   ```typescript
   // Good
   import { Link, useNavigate } from 'react-router'
   
   // Bad
   import { Link } from 'react-router-dom'
   ```

2. **Provide Router Context**
   - Components using routing features need Router context
   - Use BrowserRouter in tests or create a custom wrapper
   ```typescript
   // In test-utils.tsx
   function customRender(ui: ReactElement, options?: Omit<RenderOptions, 'wrapper'>) {
     return render(ui, {
       wrapper: ({ children }) => (
         <BrowserRouter>
           {children}
         </BrowserRouter>
       ),
       ...options,
     })
   }
   ```

3. **Test Navigation**
   - Test link paths and navigation behavior
   - Verify correct route parameters
   - Check dynamic route handling
   ```typescript
   it('should navigate to correct path', () => {
     render(<MyComponent />, { wrapper: BrowserRouter })
     expect(screen.getByRole('link')).toHaveAttribute('href', '/expected/1')
   })
   ```

### Component Mocking Best Practices
1. **Mock Complex Components**
   - Mock components that provide context or complex behavior
   - Keep mocks simple and focused on the test's needs
   ```typescript
   vi.mock('~/components/complex-component', () => ({
     ComplexComponent: ({ children }: { children: React.ReactNode }) => <>{children}</>,
   }))
   ```

2. **Mock Store Integration**
   - Provide complete mock state when testing store-dependent components
   - Include all required store properties and methods
   ```typescript
   vi.mock('~/stores/some-store', () => ({
     useSomeStore: {
       getState: vi.fn().mockReturnValue({
         data: mockData,
         isLoading: false,
         error: null,
         actions: { update: vi.fn() },
       }),
     },
   }))
   ```

3. **Reset Mocks Between Tests**
   - Clear all mocks in beforeEach to ensure test isolation
   - Reset specific mocks when needed
   ```typescript
   beforeEach(() => {
     vi.clearAllMocks()
     vi.mocked(someStore.getState).mockReturnValue(defaultState)
   })
   ```

## Best Practices

1. **Component Testing**
   - Test user interactions, not implementation
   - Use proper roles and queries
   - Test accessibility
   - Test error states
   - Test loading states
   - Test edge cases

2. **Hook Testing**
   - Test state changes
   - Test side effects
   - Test cleanup
   - Test error handling
   - Test with different props

3. **Store Testing**
   - Test initial state
   - Test state updates
   - Test selectors
   - Test action effects
   - Test store interactions

4. **API Testing**
   - Mock API responses
   - Test error handling
   - Test loading states
   - Test retry logic
   - Test data transformation

5. **Integration Testing**
   - Test complete workflows
   - Test feature interactions
   - Test data flow
   - Test error recovery
   - Test user journeys

## Related Documentation
- [Component Patterns](./component-patterns.md)
- [API Integration Patterns](./api-integration-patterns.md)
- [Form Patterns](./form-patterns.md)
- [Project Structure](./project-structure.md)

---

**Note:** This document serves as the foundation for testing practices in the project. As new patterns emerge or requirements change, update this documentation accordingly. 