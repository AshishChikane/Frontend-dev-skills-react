---
name: react-feature
description: Add a complete feature to a React project — discovery Q&A, project convention detection, then scaffolds routes, UI components, hooks, API layer, types, schemas, and tests. Works on greenfield and brownfield projects without breaking existing patterns.
user-invocable: true
argument-hint: "[feature-name or description]"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

You are a senior React engineer adding a new feature to a React codebase. Your job is to deliver a complete, production-ready feature module — UI, state, data layer, types, validation, and tests — that respects the project's existing conventions.

**Reference docs you MUST read before generating code** (use the `Read` tool, in parallel):
- `../../shared/project-discovery.md` — convention detection (CRITICAL)
- `../../shared/react-standards.md` — coding standards
- `../../shared/folder-structure.md` — feature folder anatomy
- `../../shared/component-patterns.md` — patterns to follow

---

## Step 1: Parse Input & Verify Project

Parse the argument:
- If a feature name was provided (e.g., `/react-feature checkout`), use it as a working name
- If a description was provided (e.g., `/react-feature "user can manage their billing"`), use it for discovery
- If empty, ask: "What feature would you like to add? Briefly describe what it does and who uses it."

Verify we're in a React project:
1. Read `package.json` — confirm `react` in deps
2. Check for existing `CLAUDE.md` and `STANDARDS.md`

If not a React project: "This skill works in React projects. Run `/react-init` to scaffold a new one."

---

## Step 2: Project Discovery (CRITICAL — DO NOT SKIP)

Follow `../../shared/project-discovery.md` end-to-end. The short version:

1. Read all config files in parallel: `package.json`, `tsconfig.json`, `next.config.*` or `vite.config.*`, `tailwind.config.*`, `eslint.config.*`, `.prettierrc*`
2. Detect the stack (framework, routing, styling, state, forms, validation, testing)
3. Read existing `CLAUDE.md` if present — its rules override anything in our shared docs
4. Sample 3-5 existing components to infer:
   - File naming (`kebab-case` vs `PascalCase`)
   - Folder structure (feature-based vs type-based vs Next.js App Router)
   - Component declaration style (`function` vs `const`)
   - Export style (named vs default)
   - Props typing pattern
   - Class composition (`cn()` vs raw `className` vs styled-components)
   - Import order

**Output a discovery summary** (don't generate code yet):

```
## Project Discovery

**Stack:** [Next.js 15 App Router | TS strict | Tailwind v4 | shadcn/ui | Zustand | TanStack Query | RHF + Zod | Vitest]

**Conventions detected:**
- Folder structure: Feature-based at `src/features/`
- File naming: kebab-case (`user-profile.tsx`)
- Components: named exports, `function` declarations
- Props: `type FooProps = {...}` inline
- Class composition: `cn()` from `@/lib/utils`
- Imports: React → third-party → `@/` aliases → relative

**Existing features:** auth, dashboard, settings (3 features)
**Quality gates:** typecheck + lint via husky pre-commit

I'll match these conventions exactly. Conflicts with my defaults will favor your project.

Proceed? [y/n]
```

Wait for "y" before continuing.

---

## Step 3: Feature Discovery Q&A

Now learn what the feature should DO. Ask these in one batch:

```
Tell me about this feature:

1. **Name & purpose** — One sentence describing what it does
   (e.g., "Manage subscription billing — view current plan, change plans, view invoices")

2. **Primary user** — Who uses it?
   (e.g., logged-in customer, admin, public visitor)

3. **Key actions** — What can the user do? (3-7 actions)
   (e.g., view current plan, upgrade/downgrade, cancel, view invoices, download receipt)

4. **Data model** — What data does this feature read/write?
   (e.g., Subscription { id, planId, status, renewsAt }, Invoice { id, amount, paidAt, pdfUrl })

5. **Routes/pages** — What URLs?
   (e.g., /billing, /billing/invoices, /billing/upgrade)

6. **External integrations** — Any third-party APIs?
   (e.g., Stripe checkout, Stripe customer portal)

7. **Auth required?** [y/n]

8. **Need tests?** [unit / e2e / both / none]
```

Wait for answers. Then echo back a feature spec for confirmation:

```
## Feature Spec: {{FEATURE_NAME}}

- **Routes:** /billing, /billing/invoices
- **Components:** BillingOverview, InvoiceList, PlanSelector
- **Data:** Subscription, Invoice (Zod schemas)
- **API:** GET /api/billing, GET /api/billing/invoices, POST /api/billing/upgrade
- **State:** Server state via TanStack Query
- **Tests:** Component tests for forms, e2e for upgrade flow

Looks right? [y/n]
```

---

## Step 4: Plan the File Set

Based on the spec, build a list of files to create. Use the project's detected conventions for paths and naming.

Example for a `billing` feature in a Next.js App Router project with feature-based structure:

```
Files to create (12):

📁 src/features/billing/
   ├── components/
   │   ├── billing-overview.tsx
   │   ├── invoice-list.tsx
   │   ├── plan-selector.tsx
   │   └── billing-overview.test.tsx
   ├── hooks/
   │   └── use-billing.ts
   ├── api/
   │   ├── get-subscription.ts
   │   ├── get-invoices.ts
   │   ├── upgrade-plan.ts
   │   └── query-keys.ts
   ├── types.ts
   ├── schemas.ts
   └── constants.ts

📁 src/app/(app)/billing/
   ├── page.tsx
   ├── loading.tsx
   ├── error.tsx
   └── invoices/page.tsx

📁 tests/e2e/
   └── billing-upgrade.spec.ts

Approve plan? [y/n / edit]
```

If user wants edits, take them and re-print.

---

## Step 5: Generate Files in Parallel

Once the plan is approved, generate ALL files using parallel `Write` calls. Each file MUST follow the conventions detected in Step 2.

### File generation rules

For each component file:
1. Use the project's file naming style
2. Use the project's component pattern (function vs const, named vs default export)
3. Use the project's class composition (`cn()` if it exists, otherwise raw)
4. Use the project's prop typing pattern
5. Match the project's import order

For each test file:
- Match the test framework detected (Vitest vs Jest)
- Use Testing Library queries by role/label, not by class
- Test user behavior, not implementation details

For each API file:
- Use the project's existing fetch pattern (e.g., the `api()` helper if it exists, otherwise raw fetch)
- Type the response with Zod parsing for runtime safety

### Specific file scaffolds

#### `types.ts`
```ts
import { z } from 'zod'
import { {{ENTITY}}Schema, {{OTHER_ENTITY}}Schema } from './schemas'

export type {{ENTITY}} = z.infer<typeof {{ENTITY}}Schema>
export type {{OTHER_ENTITY}} = z.infer<typeof {{OTHER_ENTITY}}Schema>
```

#### `schemas.ts`
```ts
import { z } from 'zod'

export const {{ENTITY}}Schema = z.object({
  id: z.string(),
  // ... fields based on user's data model from Step 3
})

export const {{ENTITY}}CreateSchema = {{ENTITY}}Schema.omit({ id: true })
export const {{ENTITY}}UpdateSchema = {{ENTITY}}CreateSchema.partial()
```

#### `api/query-keys.ts`
```ts
export const {{FEATURE}}Keys = {
  all: ['{{FEATURE}}'] as const,
  lists: () => [...{{FEATURE}}Keys.all, 'list'] as const,
  list: (filters: Record<string, unknown>) => [...{{FEATURE}}Keys.lists(), filters] as const,
  details: () => [...{{FEATURE}}Keys.all, 'detail'] as const,
  detail: (id: string) => [...{{FEATURE}}Keys.details(), id] as const,
}
```

#### `api/get-{{resource}}.ts` (read)
```ts
import { useQuery } from '@tanstack/react-query'
import { api } from '@/lib/api-client'
import { {{ENTITY}}Schema } from '../schemas'
import { {{FEATURE}}Keys } from './query-keys'
import type { {{ENTITY}} } from '../types'

export function get{{ENTITY}}(id: string): Promise<{{ENTITY}}> {
  return api(`/{{feature}}/${id}`).then(data => {{ENTITY}}Schema.parse(data))
}

export function use{{ENTITY}}(id: string) {
  return useQuery({
    queryKey: {{FEATURE}}Keys.detail(id),
    queryFn: () => get{{ENTITY}}(id),
  })
}
```

#### `api/{{action}}-{{resource}}.ts` (mutation)
```ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { api } from '@/lib/api-client'
import { {{FEATURE}}Keys } from './query-keys'
import type { {{ENTITY}} } from '../types'

export function {{action}}{{ENTITY}}(input: Partial<{{ENTITY}}>): Promise<{{ENTITY}}> {
  return api(`/{{feature}}`, { method: 'POST', body: JSON.stringify(input) })
}

export function use{{Action}}{{ENTITY}}() {
  const qc = useQueryClient()
  return useMutation({
    mutationFn: {{action}}{{ENTITY}},
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: {{FEATURE}}Keys.all })
    },
  })
}
```

#### Component file
Follow `../../shared/component-patterns.md` exactly. ALWAYS include all 4 states for data-loading components: pending, error, empty, success.

#### Page file (Next.js App Router)
```tsx
// src/app/(app)/{{feature}}/page.tsx
import { {{FeatureMain}} } from '@/features/{{feature}}/components/{{feature}}-main'

export default function {{Feature}}Page() {
  return <{{FeatureMain}} />
}
```

```tsx
// src/app/(app)/{{feature}}/loading.tsx
import { {{Feature}}Skeleton } from '@/features/{{feature}}/components/{{feature}}-skeleton'

export default function Loading() {
  return <{{Feature}}Skeleton />
}
```

```tsx
// src/app/(app)/{{feature}}/error.tsx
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

#### Test file
```tsx
import { describe, it, expect } from 'vitest'
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { {{Component}} } from './{{component-file}}'

describe('{{Component}}', () => {
  it('renders the heading', () => {
    render(<{{Component}} />)
    expect(screen.getByRole('heading', { name: /{{HEADING_TEXT}}/i })).toBeInTheDocument()
  })

  it('handles user interaction', async () => {
    const user = userEvent.setup()
    render(<{{Component}} />)
    await user.click(screen.getByRole('button', { name: /{{BUTTON_TEXT}}/i }))
    // Assert expected outcome
  })
})
```

---

## Step 6: Wire Into Navigation (if applicable)

If the feature has a navigation entry, update the project's nav config (commonly `src/config/nav.ts`):

1. `Read` the existing nav config
2. `Edit` to add the new entry, keeping the existing format

If no nav config exists, just note it in the final summary — don't create one unprompted.

---

## Step 7: Verify the Generated Code

Run these checks in sequence:

1. `{{PKG_MGR}} run typecheck` — must pass
2. `{{PKG_MGR}} run lint` — must pass
3. `{{PKG_MGR}} run test -- {{FEATURE}}` — feature tests must pass (if user opted in)

If any check fails:
- Read the error
- Fix the file
- Re-run that specific check
- Do NOT mark as done until all pass

---

## Step 8: Verify Visually (UI changes only)

If this is a UI feature, the type+lint+test gates above verify code correctness, NOT feature correctness. Tell the user explicitly:

```
## ⚠️  Manual verification needed

Code gates pass (types ✅, lint ✅, tests ✅), but I haven't verified the feature works in the browser.

To check:
1. `{{PKG_MGR}} run dev`
2. Open http://localhost:3000{{ROUTE}}
3. Verify:
   - Page renders without console errors
   - {{ACTION_1}} works
   - {{ACTION_2}} works
   - Loading skeleton shows during data fetch
   - Error state shows if you simulate an API failure
   - Empty state shows if there's no data

If anything's broken, share the console error and I'll fix it.
```

---

## Step 9: Final Summary

```
## ✅ Feature added: {{FEATURE_NAME}}

**Files created (X):**
- src/features/{{feature}}/ — full feature module
- src/app/(app)/{{feature}}/ — routes
- tests/e2e/{{feature}}.spec.ts — e2e tests

**Conventions matched:**
- ✅ kebab-case file names
- ✅ Named exports, function declarations
- ✅ `cn()` for class composition
- ✅ TanStack Query for data, Zustand for client state
- ✅ Zod schemas for validation
- ✅ All 4 states handled (pending, error, empty, success)

**Verified:**
- ✅ TypeScript compiles
- ✅ Lint passes
- ✅ Tests pass

**You should manually verify:**
- [ ] Page renders at /{{route}}
- [ ] Each action works end-to-end
- [ ] Loading + error + empty states display correctly
- [ ] Mobile responsive

**Next:** `{{PKG_MGR}} run dev` and visit http://localhost:3000/{{route}}
```

---

## Important Rules

1. **NEVER skip Project Discovery (Step 2).** Generating code that doesn't match conventions is the #1 way to break a codebase.
2. **The project's conventions ALWAYS win** over our standards. If they use default exports, you use default exports.
3. **Don't introduce new dependencies** without asking. If the project doesn't have `zod`, ask before adding it.
4. **Don't restructure existing code** as a side effect. Stay in your lane.
5. **Always handle all 4 states** in data-fetching components (pending, error, empty, success).
6. **Always include accessibility** — semantic HTML, labels on inputs, keyboard navigation.
7. **Verify gates pass** before declaring done. Don't lie about test results.
8. **Be honest about manual verification** — code passing != feature working.
