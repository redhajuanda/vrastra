# Form Patterns

This document covers form-related patterns and best practices in the project. The examples provided are meant to be illustrative rather than prescriptive - you should adapt these patterns to your specific use case while following the core principles.

## Table of Contents
- [Overview](#overview)
- [Core Principles](#core-principles)
- [Basic Implementation](#basic-implementation)
- [Form Components](#form-components)
- [Form Validation](#form-validation)
- [Form Submission](#form-submission)
- [Best Practices](#best-practices)
- [Related Documentation](#related-documentation)

## Overview

The project uses React Hook Form for form management and Zod for schema validation, combined with local shadcn/ui form components. This combination provides type-safe form handling with efficient validation and error management. While we provide recommended patterns, the specific implementation details can be adapted based on your requirements.

## Core Principles

1. **Type Safety**
   - Use Zod schemas to define form data structure
   - Leverage TypeScript inference for form types
   - Maintain strict type checking throughout form handling

2. **User Experience**
   - Provide immediate feedback for validation errors
   - Show clear loading states during submission
   - Handle errors gracefully with meaningful messages
   - Consider accessibility in form design

3. **Performance**
   - Use controlled components judiciously
   - Implement proper form reset handling
   - Consider form context for complex forms
   - Optimize re-renders in large forms

## Basic Implementation

Here's a basic form implementation example that demonstrates the core principles. Remember this is just an example - adapt it based on your specific needs:

```typescript
import { useState } from 'react'
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import * as z from 'zod'
import { toast } from 'sonner'
import { Button } from '~/components/ui/button'
import { Input } from '~/components/ui/input'
import { Form, FormField, FormItem, FormLabel, FormMessage } from '~/components/ui/form'

// Define your form schema - adapt validation rules to your needs
const formSchema = z.object({
  title: z.string().min(1, 'Title is required'),
  description: z.string().optional(),
})

// Infer the type from schema
type FormValues = z.infer<typeof formSchema>

export const ExampleForm = () => {
  const [isSubmitting, setIsSubmitting] = useState(false)

  const form = useForm<FormValues>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      title: '',
      description: '',
    },
  })

  const onSubmit = async (values: FormValues) => {
    try {
      setIsSubmitting(true)
      
      // Your submission logic here
      await submitData(values)
      
      toast.success('Form submitted successfully')
      form.reset()
    } catch (error) {
      // Handle errors appropriately
      toast.error('Failed to submit form')
      console.error('Submission error:', error)
    } finally {
      setIsSubmitting(false)
    }
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
        <FormField
          control={form.control}
          name="title"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Title</FormLabel>
              <Input {...field} />
              <FormMessage />
            </FormItem>
          )}
        />

        <FormField
          control={form.control}
          name="description"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Description</FormLabel>
              <Input {...field} />
              <FormMessage />
            </FormItem>
          )}
        />

        <Button type="submit" disabled={isSubmitting}>
          {isSubmitting ? 'Submitting...' : 'Submit'}
        </Button>
      </form>
    </Form>
  )
}
```

This example demonstrates:
- Type-safe form handling with Zod and TypeScript
- Basic validation rules
- Loading state management
- Error handling with toast notifications
- Form reset on successful submission
- Accessible form structure

Adapt this pattern based on your needs:
- Add more complex validation rules
- Customize error handling
- Enhance loading states
- Add field-specific components
- Implement custom submission logic
- Add additional user feedback

## Form Components

The project uses local shadcn/ui form components from `~/components/ui/`, but you can extend or modify these based on your needs. Here's a basic example of form field composition:

```typescript
// Example form field composition - adapt based on your needs
<FormField
  control={form.control}
  name="fieldName"
  render={({ field }) => (
    <FormItem>
      <FormLabel>Field Label</FormLabel>
      <Input {...field} />
      <FormMessage />
    </FormItem>
  )}
/>
```

Choose and compose components based on your specific requirements. You can also create custom form components following similar patterns.

## Form Validation

Zod provides flexible validation capabilities. Here's a basic example:

```typescript
// Example schema - adapt validation rules to your needs
const formSchema = z.object({
  field: z.string().min(1, 'Required'),
  // Add other fields as needed
})
```

Key validation features:
- Basic validations (required, min/max, regex)
- Custom validation rules
- Async validation
- Cross-field validation
- Conditional validation

Implement the validation rules that make sense for your use case while maintaining good user experience.

## Form Submission

Form submission patterns should be adapted to your specific needs. Consider these aspects:

1. **Error Handling**
   - API errors (400, 401, 403, etc.)
   - Network errors
   - Validation errors
   - Custom error scenarios

2. **Loading States**
   - Visual feedback during submission
   - Disable form during submission
   - Handle long-running submissions

3. **Success Handling**
   - Success feedback
   - Form reset
   - Navigation/redirect
   - Data updates

Example structure (adapt as needed):

```typescript
const onSubmit = async (values: FormValues) => {
  try {
    // Your submission logic
  } catch (error) {
    // Your error handling
  }
}
```

## Best Practices

1. **Form Organization**
   - Keep form components in feature-specific directories
   - Split large forms into logical sub-components
   - Consider form state management patterns:
     - Local state for simple forms
     - Form context for complex forms
     - Global state for cross-component form data
   - Implement proper cleanup and reset logic

2. **Type Safety**
   - Define clear interfaces for form data
   - Use TypeScript generics effectively
   - Maintain type consistency across the form lifecycle
   - Consider using branded types for specialized fields
   - Implement proper type guards for API responses

3. **Performance Optimization**
   - Use form defaultValues for initial state
   - Implement proper form reset handling
   - Consider using form context for complex forms
   - Optimize re-renders:
     - Use memo for expensive computations
     - Split form into logical field groups
     - Consider using form arrays for dynamic fields
   - Implement proper cleanup for subscriptions and side effects

4. **Error Handling**
   - Implement comprehensive error boundaries
   - Provide clear error messages:
     - Field-level validation errors
     - Form-level validation errors
     - API/submission errors
   - Consider error recovery strategies:
     - Retry mechanisms
     - Partial form submission
     - Data recovery
   - Implement proper error logging

5. **Accessibility**
   - Use semantic HTML elements
   - Implement proper ARIA attributes
   - Ensure keyboard navigation
   - Provide clear error messages
   - Consider screen reader compatibility
   - Test with accessibility tools

6. **Testing**
   - Write comprehensive unit tests
   - Implement integration tests for form flows
   - Test error scenarios
   - Test accessibility
   - Consider end-to-end testing for critical forms

7. **Documentation**
   - Document form validation rules
   - Document custom components
   - Document state management decisions
   - Document error handling strategies
   - Keep documentation updated with changes

8. **Security**
   - Implement proper data sanitization
   - Consider XSS prevention
   - Implement CSRF protection
   - Handle sensitive data appropriately
   - Follow security best practices for file uploads

9. **Maintainability**
   - Use consistent naming conventions
   - Implement proper code organization
   - Consider reusability patterns
   - Document complex logic
   - Follow project coding standards

10. **User Experience**
    - Provide immediate feedback
    - Implement proper loading states
    - Consider mobile/responsive design
    - Implement proper form navigation
    - Consider multi-step forms when appropriate
    - Implement proper validation timing
    - Consider auto-save for long forms
    - Implement proper form restoration
    - Consider offline support
    - Use toast notifications effectively:
      - Show success messages after successful submissions
      - Display error messages for failed submissions
      - Consider toast duration based on message importance
      - Use appropriate toast variants (success, error, info)
      - Position toasts consistently across the application
      - Ensure toast messages are clear and actionable

## Related Documentation
- [Component Patterns](./component-patterns.md) - For general component guidelines
- [shadcn/ui Components](./shadcn-ui-components.md) - For detailed UI component documentation
- [API Integration Patterns](./api-integration-patterns.md) - For form submission and API integration
- [Project Structure](./project-structure.md) - For understanding where to place form components

Remember that these practices are guidelines rather than strict rules. Adapt them based on:
- Your specific use case
- Project requirements
- Team preferences
- Performance needs
- User experience goals
- Maintenance considerations 