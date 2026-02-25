---
name: vastra-forms
description: Documents form implementation with React Hook Form, Zod, and shadcn/ui in the Vastra template. Use when building forms, implementing validation, or handling form submission.
---

# Vastra Form Patterns

## Stack

- **React Hook Form** — form state and submission
- **Zod** — schema validation via `@hookform/resolvers/zod`
- **shadcn/ui** — Form, FormField, FormItem, FormLabel, FormMessage

## Basic Implementation

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import * as z from 'zod'
import { Form, FormField, FormItem, FormLabel, FormMessage } from '~/components/ui/form'
import { Input } from '~/components/ui/input'
import { Button } from '~/components/ui/button'

const formSchema = z.object({
  title: z.string().min(1, 'Title is required'),
  description: z.string().optional(),
})

type FormValues = z.infer<typeof formSchema>

export const ExampleForm = () => {
  const form = useForm<FormValues>({
    resolver: zodResolver(formSchema),
    defaultValues: { title: '', description: '' },
  })

  const onSubmit = async (values: FormValues) => {
    try {
      await submitData(values)
      toast.success('Submitted')
      form.reset()
    } catch {
      toast.error('Failed to submit')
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
        <Button type="submit" disabled={form.formState.isSubmitting}>Submit</Button>
      </form>
    </Form>
  )
}
```

## Form Field Pattern

```tsx
<FormField
  control={form.control}
  name="fieldName"
  render={({ field }) => (
    <FormItem>
      <FormLabel>Label</FormLabel>
      <Input {...field} />
      <FormMessage />
    </FormItem>
  )}
/>
```

## Key Principles

- **Type safety**: Zod schema + `z.infer<>` for form types
- **Loading state**: Disable submit during `form.formState.isSubmitting`
- **Error handling**: Toast for success/failure, form.reset() on success
- **Placement**: Form components in `features/<feature>/components/`

## Additional Resources

See `.vastra/docs/form-patterns.md` for full patterns.
