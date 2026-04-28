# React Frontend Standards (Canonical Reference)

This is the canonical standards document for the `react-frontend-dev` plugin. Every skill references this. Use it as the **default** for greenfield projects and as the **comparison baseline** when auditing brownfield projects.

**Golden rule:** In an existing project, the project's own conventions ALWAYS win over this document. Use this only as a fallback when the project hasn't decided.

---

## 1. TypeScript

### 1.1 Configuration
- **strict mode: ON.** All flags: `strict`, `noUncheckedIndexedAccess`, `noImplicitOverride`
- **target:** `ES2022` or newer
- **moduleResolution:** `Bundler` (Vite/Next 14+) or `NodeNext`
- **paths:** Always set up `@/*` → `src/*` (or `./src/*`) alias

### 1.2 Type usage
- ✅ Use `type` for unions, intersections, primitives, props
- ✅ Use `interface` only when extension/declaration merging is needed
- ❌ Never use `any`. Use `unknown` and narrow, or define the type
- ❌ Never use `as` to cast away type errors — fix the type
- ✅ Use `satisfies` for object literals that must conform to a type
- ✅ Inline simple types; extract complex ones to a `types.ts` file in the feature folder

### 1.3 Component prop typing
```tsx
type ButtonProps = {
  variant?: 'primary' | 'secondary'
  size?: 'sm' | 'md' | 'lg'
  children: React.ReactNode
} & React.ButtonHTMLAttributes<HTMLButtonElement>

export function Button({ variant = 'primary', size = 'md', ...props }: ButtonProps) {
  // ...
}
```

---

## 2. Component Patterns

### 2.1 Function declarations
- Use `function ComponentName()` for top-level components (better stack traces, hoisting)
- Use `const Component = () =>` only for closures or memoized components

### 2.2 Exports
- **Prefer named exports** for components, hooks, utilities
- **Default export only** when required by framework (Next.js pages, lazy routes)
- Avoid `index.ts` re-export barrels in feature folders — they slow type-checking and break tree-shaking. One exception: a public API barrel at the feature root if external consumers need a stable surface

### 2.3 Composition over configuration
- ✅ Slot patterns and `children` for layout components
- ❌ Avoid 10+ boolean props — split the component
- ✅ Compound components for related UI (`<Tabs>`, `<Tabs.List>`, `<Tabs.Panel>`)

### 2.4 Component size
- Single component file: aim for **< 200 lines**. If it grows past 300, split it
- One component per file (with sub-components allowed if only used internally)

### 2.5 Prop forwarding
- Spread `...props` onto the root element for flexibility
- Use `forwardRef` when the component is meant to receive a ref (form inputs, focusable elements). With React 19, `ref` is a regular prop — prefer that

---

## 3. Hooks

### 3.1 Custom hooks
- Name: `use<Thing>` (e.g., `useDebounce`, `useUser`)
- One hook per file, named export
- Co-locate with the feature that uses it; lift to `src/hooks/` only when used by 3+ features

### 3.2 Effects
- Use `useEffect` only for synchronization with external systems (DOM, network, subscriptions)
- ❌ Don't use `useEffect` for derived state — compute it during render
- ❌ Don't use `useEffect` for event handlers — handle in the event itself
- Always include exhaustive deps; if you genuinely need to skip, document why

### 3.3 State
- **Local state:** `useState` for simple, `useReducer` for state with multiple transitions
- **Shared client state:** Zustand (default) — small, no boilerplate
- **Server state:** TanStack Query — never store server data in `useState` or Zustand
- **URL state:** Use the router's search params, not local state, for filters/pagination
- **Form state:** React Hook Form, never roll your own

---

## 4. Styling

### 4.1 Tailwind (default)
- **Tailwind v4** for new projects (CSS-first config)
- Use the `cn()` helper (clsx + tailwind-merge) for conditional classes
- Long class lists → extract to a `cva` (class-variance-authority) variant config

### 4.2 Class organization
Order classes consistently. Recommended (Tailwind official plugin can enforce):
1. Layout (`flex`, `grid`, `block`)
2. Position (`absolute`, `relative`, `top-`, `inset-`)
3. Sizing (`w-`, `h-`, `min-`, `max-`)
4. Spacing (`p-`, `m-`, `gap-`)
5. Typography (`text-`, `font-`, `leading-`)
6. Color (`bg-`, `text-`, `border-`)
7. Effects (`shadow-`, `opacity-`, `transition-`)
8. Interactivity (`hover:`, `focus:`, `disabled:`)

### 4.3 Design tokens
Define tokens in `tailwind.config.ts` (or CSS variables for v4):
- Color scale (50–950 for each brand color)
- Spacing scale (use Tailwind's default unless designer requires custom)
- Font sizes with line-heights
- Border radii (`sm`, `md`, `lg`, `xl`, `2xl`, `full`)
- Shadows (`xs` through `2xl`)

### 4.4 No inline styles
Avoid `style={{ ... }}` except for dynamic values (e.g., `style={{ width: progress + '%' }}`). For static styling, always use Tailwind classes.

---

## 5. Folder Structure (Feature-Based — Default)

See [folder-structure.md](./folder-structure.md) for the full breakdown.

```
src/
├── app/                    # Next.js App Router (or routes/ for TanStack Router)
│   ├── layout.tsx
│   ├── page.tsx
│   └── (auth)/
│       └── login/page.tsx
├── features/               # Feature modules
│   └── checkout/
│       ├── components/
│       ├── hooks/
│       ├── api/
│       ├── types.ts
│       └── checkout.test.ts
├── components/             # Shared UI primitives (Button, Input, Modal)
│   └── ui/                 # shadcn/ui components live here
├── hooks/                  # Truly shared hooks (used by 3+ features)
├── lib/                    # Pure utilities, third-party clients
│   ├── utils.ts            # cn(), formatters
│   ├── api-client.ts
│   └── analytics.ts
├── types/                  # Global type definitions
└── styles/                 # Global CSS, theme files
```

---

## 6. Data Fetching

### 6.1 Server data → TanStack Query (always)
- Define query keys as a const array: `['users', userId]`
- Centralize keys in a `queryKeys.ts` per feature for refactor safety
- Use `useQuery` for reads, `useMutation` for writes
- Invalidate related queries in `onSuccess`

### 6.2 Loading & error states
Every data-fetching component must handle:
- **Pending:** Show a skeleton matching the final layout (not a generic spinner)
- **Error:** Show a user-readable error with a retry action
- **Empty:** Show an empty state with a CTA, not a blank screen
- **Success:** The actual data

### 6.3 Mutations
- Optimistic updates for fast-feeling UI when the operation rarely fails
- Always handle the rollback path

### 6.4 Server Components (Next.js)
- Default to Server Components — only add `'use client'` when you need state, effects, or browser APIs
- Push `'use client'` boundaries as deep into the tree as possible
- Fetch data in Server Components, pass as props to client components

---

## 7. Forms

- React Hook Form for state, Zod for validation
- One Zod schema per form, exported alongside the component
- Show inline errors below each field
- Disable submit during pending; show a loading indicator
- Show a success state after submission

---

## 8. Routing

### 8.1 Next.js App Router
- Use route groups `(group)/` to organize without affecting URL
- Use `loading.tsx`, `error.tsx`, `not-found.tsx` for every route segment
- Server-side params validation with Zod

### 8.2 TanStack Router
- File-based routing under `src/routes/`
- Validate search params with `validateSearch`
- Use `loader` for data fetching where possible

---

## 9. Accessibility (WCAG 2.2 AA minimum)

- ✅ Semantic HTML first — `<button>` not `<div onClick>`
- ✅ All interactive elements keyboard-accessible (Tab, Enter, Escape)
- ✅ Visible focus rings — never `outline: none` without an alternative
- ✅ All images have meaningful `alt` text (or `alt=""` for decorative)
- ✅ Form inputs have associated `<label>`
- ✅ Color contrast ≥ 4.5:1 for text, 3:1 for large text
- ✅ ARIA only when semantic HTML can't express it
- ✅ Use a headless library (Radix UI / shadcn) for complex widgets — they get a11y right

---

## 10. Performance

- ✅ Code-split routes (automatic in Next.js / TanStack Router)
- ✅ Lazy-load below-the-fold heavy components with `React.lazy` + `Suspense`
- ✅ Use `next/image` or `<img loading="lazy" decoding="async">` with width/height set
- ✅ Memoize expensive computations with `useMemo`; expensive components with `React.memo`
- ❌ Don't memoize prematurely — measure first
- ✅ Use `transition` for non-urgent state updates (React 19 `useTransition`)
- ✅ Avoid client-side waterfalls — fetch in parallel where possible

---

## 11. Testing

### 11.1 What to test
- **Unit:** pure functions, hooks (with `renderHook`)
- **Component:** user behavior with Testing Library (`getByRole`, `userEvent`)
- **Integration:** feature flows (e.g., complete checkout flow)
- **E2E (Playwright):** critical user journeys only — login, checkout, signup

### 11.2 Test file location
- Co-locate: `Button.tsx` ↔ `Button.test.tsx`
- E2E in a separate `e2e/` or `tests/` folder

### 11.3 What NOT to test
- ❌ Implementation details (internal state, instance methods)
- ❌ Third-party library behavior
- ❌ Snapshots for anything dynamic — they become noise

---

## 12. Code Quality

### 12.1 Linting
- ESLint with `@typescript-eslint`, `react`, `react-hooks`, `jsx-a11y`, `import`
- OR Biome for an all-in-one (faster, less config)

### 12.2 Formatting
- Prettier (or Biome's formatter)
- 2-space indent, single quotes (configurable per project), trailing commas, no semis (or with semis — pick one and stick to it)

### 12.3 Pre-commit
- Husky + lint-staged: run ESLint + Prettier on staged files
- Optionally: `tsc --noEmit` on commit for fast type checks

### 12.4 Naming
- **Components:** `PascalCase` (`UserProfile`)
- **Files:** match project — `kebab-case.tsx` is most common, `PascalCase.tsx` also fine
- **Hooks:** `useThing`
- **Constants:** `SCREAMING_SNAKE_CASE`
- **Booleans:** `is`, `has`, `can`, `should` prefix (`isLoading`, `hasError`)
- **Event handlers:** `handle<Event>` for definitions, `on<Event>` for props

---

## 13. Error Handling

- ✅ Use Error Boundaries at route level (Next.js `error.tsx`)
- ✅ Distinguish expected errors (validation) from unexpected (network, server)
- ✅ Never `console.log` — use a logger that can be silenced in production
- ✅ Send unexpected errors to monitoring (Sentry, etc.) — don't swallow them
- ❌ No empty `catch` blocks

---

## 14. Security

- ✅ Never trust client input — validate on the server too
- ✅ Sanitize any HTML rendered with `dangerouslySetInnerHTML` (avoid if possible)
- ✅ Use `httpOnly` cookies for session tokens, not `localStorage`
- ✅ Set proper CSP headers in `next.config.js`
- ✅ Keep dependencies updated; run `npm audit` or use Dependabot
- ❌ Never commit `.env` files; use `.env.example` for the schema

---

## 15. What "Done" Means

A feature is done when:
1. It works (manual happy path verified)
2. It handles loading, error, empty, success states
3. It's keyboard-accessible
4. It works on mobile (responsive, touch-friendly)
5. Types compile cleanly
6. Lint passes
7. Tests cover the critical path
8. No console errors or warnings in dev
