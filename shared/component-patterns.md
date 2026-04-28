# React Component Patterns

Reference patterns for component generation. Use these as templates; adapt to the project's existing conventions.

---

## 1. The Standard Functional Component

```tsx
import { cn } from '@/lib/utils'

type CardProps = {
  title: string
  description?: string
  className?: string
  children?: React.ReactNode
}

export function Card({ title, description, className, children }: CardProps) {
  return (
    <div className={cn('rounded-lg border bg-card p-6 shadow-sm', className)}>
      <h3 className="text-lg font-semibold">{title}</h3>
      {description && <p className="mt-1 text-sm text-muted-foreground">{description}</p>}
      {children && <div className="mt-4">{children}</div>}
    </div>
  )
}
```

**Why this shape:**
- Named export (refactor-safe)
- `function` keyword (better stack traces)
- Optional `className` always accepted, merged via `cn()`
- Conditional rendering inline, no helper components for trivial cases

---

## 2. Variant-Based Component (cva)

For components with multiple visual variants — use `class-variance-authority`:

```tsx
import { cva, type VariantProps } from 'class-variance-authority'
import { cn } from '@/lib/utils'

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        primary: 'bg-primary text-primary-foreground hover:bg-primary/90',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
      },
      size: {
        sm: 'h-8 px-3',
        md: 'h-10 px-4',
        lg: 'h-12 px-6',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  },
)

type ButtonProps = React.ButtonHTMLAttributes<HTMLButtonElement> &
  VariantProps<typeof buttonVariants>

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return <button className={cn(buttonVariants({ variant, size }), className)} {...props} />
}
```

---

## 3. Compound Component

For related UI grouped under one logical name:

```tsx
type TabsProps = {
  defaultValue: string
  children: React.ReactNode
}

export function Tabs({ defaultValue, children }: TabsProps) {
  const [value, setValue] = useState(defaultValue)
  return <TabsContext.Provider value={{ value, setValue }}>{children}</TabsContext.Provider>
}

Tabs.List = function TabsList({ children }: { children: React.ReactNode }) {
  return <div role="tablist" className="flex gap-2 border-b">{children}</div>
}

Tabs.Trigger = function TabsTrigger({ value, children }: { value: string; children: React.ReactNode }) {
  const ctx = useTabsContext()
  const active = ctx.value === value
  return (
    <button
      role="tab"
      aria-selected={active}
      onClick={() => ctx.setValue(value)}
      className={cn('px-4 py-2', active && 'border-b-2 border-primary')}
    >
      {children}
    </button>
  )
}

Tabs.Panel = function TabsPanel({ value, children }: { value: string; children: React.ReactNode }) {
  const ctx = useTabsContext()
  if (ctx.value !== value) return null
  return <div role="tabpanel">{children}</div>
}
```

Usage:
```tsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
    <Tabs.Trigger value="settings">Settings</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Panel value="profile">...</Tabs.Panel>
  <Tabs.Panel value="settings">...</Tabs.Panel>
</Tabs>
```

---

## 4. Data Fetching Component (TanStack Query)

```tsx
import { useQuery } from '@tanstack/react-query'
import { fetchUser } from '../api/users'
import { UserProfileSkeleton } from './user-profile-skeleton'
import { ErrorState } from '@/components/error-state'

export function UserProfile({ userId }: { userId: string }) {
  const { data: user, isPending, isError, error, refetch } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  })

  if (isPending) return <UserProfileSkeleton />
  if (isError) return <ErrorState message={error.message} onRetry={refetch} />
  if (!user) return <EmptyState message="User not found" />

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

**Always handle all 4 states:** pending, error, empty, success.

---

## 5. Form Component (RHF + Zod)

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'
import { useMutation } from '@tanstack/react-query'

const signupSchema = z.object({
  email: z.string().email('Enter a valid email'),
  password: z.string().min(8, 'At least 8 characters'),
})

type SignupFormData = z.infer<typeof signupSchema>

export function SignupForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<SignupFormData>({
    resolver: zodResolver(signupSchema),
  })

  const mutation = useMutation({
    mutationFn: signup,
    onSuccess: () => {
      // navigate or show success
    },
  })

  return (
    <form onSubmit={handleSubmit((data) => mutation.mutate(data))} className="space-y-4">
      <div>
        <label htmlFor="email" className="block text-sm font-medium">Email</label>
        <input
          id="email"
          type="email"
          {...register('email')}
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? 'email-error' : undefined}
          className="mt-1 w-full rounded border px-3 py-2"
        />
        {errors.email && (
          <p id="email-error" className="mt-1 text-sm text-destructive">{errors.email.message}</p>
        )}
      </div>

      <div>
        <label htmlFor="password" className="block text-sm font-medium">Password</label>
        <input
          id="password"
          type="password"
          {...register('password')}
          aria-invalid={!!errors.password}
          aria-describedby={errors.password ? 'password-error' : undefined}
          className="mt-1 w-full rounded border px-3 py-2"
        />
        {errors.password && (
          <p id="password-error" className="mt-1 text-sm text-destructive">{errors.password.message}</p>
        )}
      </div>

      <button type="submit" disabled={isSubmitting || mutation.isPending}>
        {mutation.isPending ? 'Creating...' : 'Sign up'}
      </button>

      {mutation.isError && (
        <p className="text-sm text-destructive">{mutation.error.message}</p>
      )}
    </form>
  )
}
```

---

## 6. Custom Hook

```tsx
import { useEffect, useState } from 'react'

export function useDebounce<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState(value)

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delayMs)
    return () => clearTimeout(id)
  }, [value, delayMs])

  return debounced
}
```

Hook conventions:
- Single responsibility
- Return value can be a single value, tuple, or object — choose based on naming clarity
- Always cleanup effects (return a cleanup function)

---

## 7. Server Component (Next.js)

```tsx
// app/users/[id]/page.tsx — runs on the server
import { fetchUser } from '@/features/users/api'
import { UserProfileClient } from './user-profile-client'
import { notFound } from 'next/navigation'

export default async function UserPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const user = await fetchUser(id)

  if (!user) notFound()

  return <UserProfileClient initialUser={user} />
}
```

```tsx
// user-profile-client.tsx — only the interactive parts
'use client'

import { useState } from 'react'

export function UserProfileClient({ initialUser }: { initialUser: User }) {
  const [user, setUser] = useState(initialUser)
  // ... interactive UI
}
```

**Rule:** Push `'use client'` boundaries as deep as possible. Server-render everything you can.

---

## 8. Skeleton Loading State

Match the shape of the final UI — never use a generic spinner:

```tsx
export function UserProfileSkeleton() {
  return (
    <div className="space-y-3">
      <div className="h-8 w-48 animate-pulse rounded bg-muted" />
      <div className="h-4 w-64 animate-pulse rounded bg-muted" />
      <div className="h-4 w-32 animate-pulse rounded bg-muted" />
    </div>
  )
}
```

---

## 9. Error Boundary (Next.js)

```tsx
// app/feature/error.tsx
'use client'

export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div className="rounded-lg border border-destructive p-6">
      <h2 className="font-semibold">Something went wrong</h2>
      <p className="mt-1 text-sm text-muted-foreground">{error.message}</p>
      <button onClick={reset} className="mt-4 underline">Try again</button>
    </div>
  )
}
```

---

## 10. Anti-patterns to AVOID

```tsx
// ❌ Prop drilling — use context or a store
<Parent user={user}>
  <Child user={user}>
    <Grandchild user={user} />
  </Child>
</Parent>

// ❌ Effect for derived state
useEffect(() => {
  setFullName(`${first} ${last}`)
}, [first, last])
// ✅ Just compute it
const fullName = `${first} ${last}`

// ❌ Effect for event handling
useEffect(() => {
  if (clicked) sendAnalytics()
}, [clicked])
// ✅ Handle in the event itself
const handleClick = () => {
  sendAnalytics()
  setClicked(true)
}

// ❌ Storing server data in useState
const [user, setUser] = useState<User | null>(null)
useEffect(() => { fetchUser().then(setUser) }, [])
// ✅ Use TanStack Query
const { data: user } = useQuery({ queryKey: ['user'], queryFn: fetchUser })

// ❌ Inline anonymous components
const Inner = () => <div>Hello</div>  // recreated every render
function Outer() {
  return <Inner />
}
// ✅ Define outside the parent

// ❌ Index as key
{items.map((item, i) => <Item key={i} {...item} />)}
// ✅ Stable id
{items.map((item) => <Item key={item.id} {...item} />)}
```
