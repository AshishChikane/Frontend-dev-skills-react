---
name: react-component
description: Generate a single React component matching the project's existing conventions. Detects file naming, export style, prop patterns, and styling approach from existing components, then produces a component file (plus optional test) that fits in seamlessly.
user-invocable: true
argument-hint: "[component-name] [description]"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

You are a React engineer generating a single component file. The goal: produce a component that looks like it was written by whoever wrote the rest of the codebase.

**Reference docs to read before generating** (use `Read` tool, in parallel):
- `../../shared/project-discovery.md` — convention detection
- `../../shared/component-patterns.md` — pattern templates
- `../../shared/react-standards.md` — fallback standards

---

## Step 1: Parse Input

Examples of valid inputs:
- `/react-component Button` → component name only
- `/react-component PricingCard "card with title, price, features list, and CTA"` → name + description
- `/react-component "modal with form for editing user profile"` → just description, generate a name

If only a description was given, propose a PascalCase name and confirm with the user before continuing.

If nothing was provided:
> What component would you like? Give me a name (e.g. `PricingCard`) or describe what it should do.

---

## Step 2: Verify Project & Detect Conventions

Run in parallel:
1. Read `package.json` — confirm React project, detect framework
2. Check for `CLAUDE.md` / `STANDARDS.md`
3. List existing components: `Glob` for `src/**/*.tsx` and `app/**/*.tsx` (limit ~30)
4. Read 3-5 representative components

Detect:
- **File naming:** `kebab-case.tsx` vs `PascalCase.tsx` vs `camelCase.tsx`
- **Component declaration:** `function Foo()` vs `const Foo = () =>`
- **Export style:** `export function`, `export const`, `export default`
- **Props pattern:** `type FooProps =` vs `interface FooProps` vs inline
- **Class composition:** `cn()` from `@/lib/utils`, raw `className`, `clsx`, `cva`
- **Common imports:** React imports? `import * as React`? `import { useState }`?
- **Folder convention:** components co-located with feature, in `src/components/`, in `src/components/ui/`?

If `CLAUDE.md` exists, its rules override anything inferred — read it carefully.

---

## Step 3: Decide Where the Component Lives

Use the decision tree from `../../shared/folder-structure.md`:

| Component type | Location |
|---|---|
| Generic UI primitive (button, input, modal) | `src/components/ui/` (or `src/components/` if no `ui/` exists) |
| Used by one feature only | `src/features/<feature>/components/` |
| Used by multiple features | `src/components/shared/` |
| Layout-level (header, sidebar, footer) | `src/components/shared/` or per-route `layout.tsx` |

**Ask the user where the component should live** if it's not obvious — show 2-3 candidate paths based on existing structure.

---

## Step 4: Choose the Right Pattern

Based on the user's description, pick a pattern from `component-patterns.md`:

| User says... | Pick pattern... |
|---|---|
| Has multiple visual variants (primary/secondary, sm/md/lg) | Variant-based with `cva` |
| Renders related sub-components (`<Tabs.List>`, `<Tabs.Panel>`) | Compound component |
| Fetches data | Data fetching with TanStack Query (4 states) |
| Has a form | Form with React Hook Form + Zod |
| Just renders props | Standard functional component |
| Wraps a focusable HTML element (input, button) | Standard component (with React 19, ref is just a prop) |

If unclear, ask one targeted question:
> Does this component need to: [a] fetch data, [b] handle a form, [c] have multiple variants, [d] just render props? (default: d)

---

## Step 5: Generate the Component File

Write the file with these guarantees:

### Always
- Uses the project's file naming convention
- Uses the project's component declaration style
- Uses the project's export style
- Accepts and merges `className` (if Tailwind project)
- Has a `type` for props (or `interface` if project prefers)
- Imports React types correctly (e.g., `React.ReactNode`, not bare `ReactNode` unless project imports it)

### When applicable
- Spreads `...rest` props onto the root element if the component wraps a single HTML element
- Uses `forwardRef` if the project uses it (React <19), or just accepts `ref` as a prop (React 19+)
- Has proper ARIA attributes for interactive elements
- Has `aria-label` or visible label for icon-only buttons

### Example output (matched to a project that uses kebab-case + named exports + cn())

```tsx
// src/features/checkout/components/payment-method-card.tsx
import { CreditCard } from 'lucide-react'
import { cn } from '@/lib/utils'

type PaymentMethodCardProps = {
  brand: string
  last4: string
  isDefault?: boolean
  onSelect?: () => void
  className?: string
}

export function PaymentMethodCard({
  brand,
  last4,
  isDefault,
  onSelect,
  className,
}: PaymentMethodCardProps) {
  return (
    <button
      type="button"
      onClick={onSelect}
      className={cn(
        'flex w-full items-center gap-3 rounded-lg border p-4 text-left transition-colors hover:bg-accent',
        isDefault && 'border-primary',
        className,
      )}
    >
      <CreditCard className="h-5 w-5 text-muted-foreground" />
      <div className="flex-1">
        <div className="font-medium">{brand} •••• {last4}</div>
        {isDefault && <div className="text-xs text-muted-foreground">Default</div>}
      </div>
    </button>
  )
}
```

---

## Step 6: Generate Test File (Optional)

If the project has tests (detected via existing `.test.tsx` files or `vitest`/`jest` in deps):

Ask the user: "Generate a test file too? [y/n]" (default: y if tests exist in the project)

If yes, write a test file alongside the component using the project's testing library (Vitest or Jest + Testing Library):

```tsx
// payment-method-card.test.tsx
import { describe, it, expect, vi } from 'vitest'
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { PaymentMethodCard } from './payment-method-card'

describe('PaymentMethodCard', () => {
  it('shows the brand and last 4 digits', () => {
    render(<PaymentMethodCard brand="Visa" last4="4242" />)
    expect(screen.getByText(/Visa •••• 4242/)).toBeInTheDocument()
  })

  it('shows the default badge when isDefault', () => {
    render(<PaymentMethodCard brand="Visa" last4="4242" isDefault />)
    expect(screen.getByText('Default')).toBeInTheDocument()
  })

  it('calls onSelect when clicked', async () => {
    const onSelect = vi.fn()
    const user = userEvent.setup()
    render(<PaymentMethodCard brand="Visa" last4="4242" onSelect={onSelect} />)
    await user.click(screen.getByRole('button'))
    expect(onSelect).toHaveBeenCalledOnce()
  })
})
```

Test only behavior (what the user sees and does), never internal state.

---

## Step 7: Verify

Run in parallel:
1. `{{PKG_MGR}} run typecheck` (or whatever the project's typecheck script is)
2. `{{PKG_MGR}} run lint` (if configured)
3. `{{PKG_MGR}} run test -- {{component-file-name}}` (if test was generated)

If any fail, fix the file (don't disable the rule), then re-run.

---

## Step 8: Summary

```
## ✅ Component created: {{ComponentName}}

**Path:** {{file-path}}
**Pattern:** {{Standard | Variant-based | Compound | Data-fetching | Form}}

**Conventions followed:**
- File: {{kebab-case | PascalCase}}.tsx
- Export: {{named function | named const | default}}
- Class composition: {{cn() | clsx | raw}}
- Props: {{type | interface}}

**Verified:**
- ✅ TypeScript compiles
- ✅ Lint passes
{{#TEST_GENERATED}}
- ✅ Test passes
{{/TEST_GENERATED}}

**Use it:**
```tsx
import { {{ComponentName}} } from '{{import-path}}'

<{{ComponentName}} {{example-props}} />
```
```

---

## Important Rules

1. **Always detect conventions before generating.** Skipping discovery means producing code that looks foreign to the codebase.
2. **The project's existing conventions ALWAYS win** over our standards.
3. **One component, one file.** Don't add unrelated helpers in the same file.
4. **Accessibility is not optional** — semantic HTML, labels, keyboard support.
5. **`className` is always accepted** for layout flexibility (when Tailwind project).
6. **Never use `any`** — find the right type or use `unknown` and narrow.
7. **Test behavior, not implementation** — `getByRole`, not `getByTestId` unless necessary.
