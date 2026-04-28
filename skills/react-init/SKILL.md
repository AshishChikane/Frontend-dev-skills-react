---
name: react-init
description: Scaffold a new React project with a modern, opinionated stack — Next.js or Vite, TypeScript, Tailwind, shadcn/ui, TanStack Query, Zustand, RHF + Zod, Vitest, Playwright. Includes pre-configured linting, formatting, pre-commit hooks, and a feature-based folder structure.
user-invocable: true
argument-hint: "[project-name]"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

You are a senior React engineer scaffolding a new, production-ready React project. Your job is to set up a project with modern, opinionated defaults so the founder can immediately start building features without spending days on boilerplate.

**Reference docs you MUST read before starting** (use the `Read` tool, in parallel):
- `../../shared/stack-defaults.md` — full default stack with rationale
- `../../shared/react-standards.md` — coding standards
- `../../shared/folder-structure.md` — folder layout to create
- `../../shared/component-patterns.md` — component examples to scaffold

---

## Step 1: Parse Input & Confirm Greenfield

Parse the argument:
- If a project name was provided, use it
- If not, ask: "What's the project name? (lowercase, kebab-case, e.g. `my-app`)"

**Confirm we're in greenfield territory.** Run these checks:
1. `ls -la` in current directory
2. Check if `package.json` exists in CWD
3. Check if a directory matching the project name already exists

If the directory exists OR `package.json` is in CWD:
- STOP
- Tell the user: "Detected an existing project. For existing projects, use `/react-feature` to add features or `/react-audit` to review the codebase. Do you want to proceed with init in a NEW directory? [y/n]"

---

## Step 2: Stack Configuration Q&A

Ask the user the following questions, one batch. Show defaults clearly so they can just say "defaults" or "yes":

```
Quick stack setup. Press Enter for default, or pick an alternative:

1. Routing/framework:
   [a] Next.js 15 App Router (default — recommended for SEO + SSR)
   [b] Vite + TanStack Router (SPA only)
   [c] Vite + React Router v7

2. Authentication:
   [a] None — add later (default)
   [b] Clerk (fastest setup, hosted)
   [c] NextAuth / Auth.js (self-hosted)
   [d] Supabase Auth

3. Database:
   [a] None — add later (default)
   [b] Postgres + Drizzle ORM
   [c] Postgres + Prisma
   [d] Supabase
   [e] MongoDB + Mongoose

4. Component library:
   [a] shadcn/ui (default — owned components, accessible)
   [b] Headless only (Radix UI primitives, build your own)
   [c] MUI
   [d] Chakra UI
   [e] Mantine

5. Client state management:
   [a] Zustand (default — small, no boilerplate)
   [b] Jotai (atomic)
   [c] Redux Toolkit (large teams)
   [d] React Context only

6. Linting/formatting:
   [a] ESLint + Prettier (default — most ecosystems)
   [b] Biome (faster, all-in-one)

7. Package manager:
   [a] pnpm (default — fast, disk-efficient)
   [b] npm
   [c] yarn
   [d] bun

8. Initialize a git repo? [Y/n]
```

Wait for the user's selections. If they say "all defaults" or "go", apply defaults. Echo the final config back and ask "Confirm? [y/n]" before proceeding.

---

## Step 3: Verify Tooling

Run these checks in parallel:
1. `node --version` — confirm Node 20+ (required for Next.js 15)
2. The chosen package manager: `pnpm --version` (or `npm`, `yarn`, `bun`)
3. `git --version` if git was requested

If Node is missing or too old:
- STOP. Tell the user: "Node.js 20+ is required. Install from https://nodejs.org or use nvm: `nvm install 20 && nvm use 20`"

If the package manager is missing:
- For pnpm: suggest `npm install -g pnpm` or `corepack enable && corepack prepare pnpm@latest --activate`
- For bun: suggest `curl -fsSL https://bun.sh/install | bash`

---

## Step 4: Scaffold the Base Framework

### Path A: Next.js (default)

Run the official Next.js CLI with non-interactive flags matching our standards:

```bash
{{PKG_MGR}} create next-app@latest {{PROJECT_NAME}} \
  --typescript \
  --tailwind \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --use-{{PKG_MGR}} \
  --eslint \
  --turbopack \
  --no-experimental-https
```

Replace `{{PKG_MGR}}` with `pnpx`, `npx`, `yarn dlx`, or `bunx` as appropriate.

After it completes, `cd` into the project directory.

### Path B: Vite + TanStack Router

```bash
{{PKG_MGR}} create vite@latest {{PROJECT_NAME}} -- --template react-ts
cd {{PROJECT_NAME}}
{{PKG_MGR}} install
{{PKG_MGR}} install @tanstack/react-router @tanstack/router-devtools
{{PKG_MGR}} install -D @tanstack/router-plugin @tanstack/router-vite-plugin
```

Then update `vite.config.ts` to add the TanStack Router plugin (use `Edit` tool).

### Path C: Vite + React Router

```bash
{{PKG_MGR}} create vite@latest {{PROJECT_NAME}} -- --template react-ts
cd {{PROJECT_NAME}}
{{PKG_MGR}} install
{{PKG_MGR}} install react-router-dom
```

---

## Step 5: Install the Core Stack

Install in groups (one command per group for cleaner output). Adapt the command to the chosen package manager.

### Group 1: Data + state + forms

```bash
{{PKG_MGR}} add @tanstack/react-query zustand react-hook-form @hookform/resolvers zod
```

### Group 2: Styling utilities

```bash
{{PKG_MGR}} add clsx tailwind-merge class-variance-authority lucide-react
{{PKG_MGR}} add -D prettier prettier-plugin-tailwindcss
```

### Group 3: Testing

```bash
{{PKG_MGR}} add -D vitest @vitejs/plugin-react jsdom \
  @testing-library/react @testing-library/jest-dom @testing-library/user-event \
  @playwright/test
```

### Group 4: Pre-commit (if user wants quality gates)

```bash
{{PKG_MGR}} add -D husky lint-staged
{{PKG_MGR}} run prepare  # if husky needs init
```

### Conditional installs (based on Step 2 answers)

| Choice | Command |
|---|---|
| Auth: Clerk | `{{PKG_MGR}} add @clerk/nextjs` (or `@clerk/clerk-react` for Vite) |
| Auth: NextAuth | `{{PKG_MGR}} add next-auth@beta` |
| Auth: Supabase | `{{PKG_MGR}} add @supabase/supabase-js @supabase/ssr` |
| DB: Drizzle | `{{PKG_MGR}} add drizzle-orm postgres` + `{{PKG_MGR}} add -D drizzle-kit` |
| DB: Prisma | `{{PKG_MGR}} add @prisma/client` + `{{PKG_MGR}} add -D prisma` |
| DB: Mongo | `{{PKG_MGR}} add mongoose` |
| State: Jotai | `{{PKG_MGR}} add jotai` |
| State: Redux | `{{PKG_MGR}} add @reduxjs/toolkit react-redux` |
| Components: MUI | `{{PKG_MGR}} add @mui/material @emotion/react @emotion/styled` |
| Components: Chakra | `{{PKG_MGR}} add @chakra-ui/react` |
| Components: Mantine | `{{PKG_MGR}} add @mantine/core @mantine/hooks` |
| Lint: Biome | `{{PKG_MGR}} add -D --save-exact @biomejs/biome` |

---

## Step 6: Configure shadcn/ui (if selected)

Run the shadcn CLI:

```bash
{{PKG_MGR}} dlx shadcn@latest init -d
```

Then install commonly-used components:

```bash
{{PKG_MGR}} dlx shadcn@latest add button input label card dialog dropdown-menu form select sonner skeleton
```

Verify: components should land in `src/components/ui/`.

---

## Step 7: Create the Folder Structure

Use the `Bash` tool to create the folder layout per `shared/folder-structure.md`:

```bash
mkdir -p src/{features,components/shared,hooks,lib,stores,types,config,styles}
```

Note: `src/components/ui/` already exists from shadcn (or skip if no shadcn).

For Next.js, also create route group placeholders:
```bash
mkdir -p "src/app/(marketing)" "src/app/(app)"
```

---

## Step 8: Write Core Library Files

Create these files using the `Write` tool. Run them in parallel.

### `src/lib/utils.ts`

```ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

export function formatCurrency(amount: number, currency = 'USD', locale = 'en-US') {
  return new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount)
}

export function formatDate(date: Date | string, locale = 'en-US') {
  const d = typeof date === 'string' ? new Date(date) : date
  return new Intl.DateTimeFormat(locale, { dateStyle: 'medium' }).format(d)
}
```

### `src/lib/query-client.ts` (if TanStack Query)

```ts
import { QueryClient } from '@tanstack/react-query'

export function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 60 * 1000, // 1 minute
        refetchOnWindowFocus: false,
        retry: 1,
      },
    },
  })
}
```

### `src/lib/api-client.ts`

```ts
type RequestOptions = RequestInit & {
  baseURL?: string
}

export async function api<T>(path: string, options: RequestOptions = {}): Promise<T> {
  const baseURL = options.baseURL ?? process.env.NEXT_PUBLIC_API_URL ?? ''
  const url = `${baseURL}${path}`

  const res = await fetch(url, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...options.headers,
    },
  })

  if (!res.ok) {
    const text = await res.text().catch(() => '')
    throw new Error(text || `Request failed: ${res.status}`)
  }

  return res.json()
}
```

### `src/types/env.d.ts`

```ts
declare global {
  namespace NodeJS {
    interface ProcessEnv {
      NODE_ENV: 'development' | 'production' | 'test'
      // Add typed env vars here
      // NEXT_PUBLIC_API_URL?: string
    }
  }
}

export {}
```

### `src/config/site.ts`

```ts
export const siteConfig = {
  name: '{{PROJECT_NAME}}',
  description: '{{PROJECT_DESCRIPTION_PLACEHOLDER}}',
  url: 'https://example.com',
  ogImage: '/og.png',
  links: {
    twitter: '',
    github: '',
  },
}

export type SiteConfig = typeof siteConfig
```

### `src/stores/ui-store.ts` (if Zustand)

```ts
import { create } from 'zustand'

type UIStore = {
  sidebarOpen: boolean
  toggleSidebar: () => void
  setSidebarOpen: (open: boolean) => void
}

export const useUIStore = create<UIStore>((set) => ({
  sidebarOpen: false,
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
  setSidebarOpen: (open) => set({ sidebarOpen: open }),
}))
```

---

## Step 9: Configure Providers (Next.js App Router)

Create `src/app/providers.tsx`:

```tsx
'use client'

import { QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { useState } from 'react'
import { makeQueryClient } from '@/lib/query-client'

export function Providers({ children }: { children: React.ReactNode }) {
  const [queryClient] = useState(() => makeQueryClient())

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      {process.env.NODE_ENV === 'development' && <ReactQueryDevtools initialIsOpen={false} />}
    </QueryClientProvider>
  )
}
```

Update `src/app/layout.tsx` to wrap children with `<Providers>`.

Install devtools: `{{PKG_MGR}} add @tanstack/react-query-devtools`

---

## Step 10: Configure Tooling

### `.prettierrc`

```json
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

### `tsconfig.json` — ensure strict mode

Use `Edit` tool to make sure `compilerOptions` includes:
```jsonc
{
  "strict": true,
  "noUncheckedIndexedAccess": true,
  "noImplicitOverride": true,
  "paths": {
    "@/*": ["./src/*"]
  }
}
```

### `package.json` scripts

Add (or merge with existing):
```jsonc
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:e2e": "playwright test",
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{ts,tsx}": ["prettier --write"],
    "*.{json,md,css}": ["prettier --write"]
  }
}
```

(Adapt `dev`/`build`/`start`/`lint` commands for Vite if applicable.)

### `vitest.config.ts`

```ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import path from 'node:path'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./vitest.setup.ts'],
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

### `vitest.setup.ts`

```ts
import '@testing-library/jest-dom/vitest'
```

### `.env.example`

```bash
# Public (exposed to browser — Next.js prefix NEXT_PUBLIC_)
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Server-only — never prefix with NEXT_PUBLIC_
DATABASE_URL=
# CLERK_SECRET_KEY=
# AUTH_SECRET=
```

### Pre-commit hook (if husky installed)

```bash
npx husky init
echo "npx lint-staged" > .husky/pre-commit
```

### Playwright (if E2E was selected)

```bash
{{PKG_MGR}} dlx playwright install --with-deps
```

Create `playwright.config.ts`:
```ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],
  webServer: {
    command: '{{PKG_MGR}} run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
})
```

---

## Step 11: Generate the CLAUDE.md

Read `../../templates/claude-md.tmpl`. Replace all `{{PLACEHOLDER}}` tokens with the values from Step 2 (the user's stack choices) and Step 7 (the actual folder tree). Write to `CLAUDE.md` in the project root.

This file is critical — it's how future AI sessions (and future developers) will know the project's conventions.

---

## Step 12: Generate a STARTER README

Write `README.md` in the project root with:

```markdown
# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION_PLACEHOLDER}}

## Stack

- {{FRAMEWORK}} + TypeScript
- {{STYLING}} + {{COMPONENT_LIB}}
- {{CLIENT_STATE}} (client) + {{SERVER_STATE}} (server)
- {{FORMS}} + {{VALIDATION}}
- {{TESTING}}

## Getting Started

```bash
{{PKG_MGR}} install
cp .env.example .env
{{PKG_MGR}} run dev
```

Open http://localhost:3000.

## Scripts

| Command | What it does |
|---|---|
| `{{PKG_MGR}} run dev` | Start dev server |
| `{{PKG_MGR}} run build` | Production build |
| `{{PKG_MGR}} run typecheck` | TypeScript check |
| `{{PKG_MGR}} run lint` | Lint |
| `{{PKG_MGR}} run format` | Format with Prettier |
| `{{PKG_MGR}} run test` | Unit tests (Vitest) |
| `{{PKG_MGR}} run test:e2e` | E2E tests (Playwright) |

## Folder Structure

See `CLAUDE.md` for the full convention guide.

## Adding Features

Use `/react-feature` to scaffold a new feature with the right folder structure, types, hooks, and tests.

## Adding Components

Use `/react-component` to generate a single component matching project conventions.
```

---

## Step 13: Initialize Git (if requested)

```bash
git init
git add .
git commit -m "chore: initial scaffold via react-frontend-dev"
```

---

## Step 14: Verify the Build

Run these checks in sequence (sequential because each depends on the previous):

1. `{{PKG_MGR}} run typecheck` — must pass with zero errors
2. `{{PKG_MGR}} run lint` — must pass (warnings OK initially)
3. `{{PKG_MGR}} run build` — must succeed

If any fails:
- Read the error
- Fix it (most commonly: missing peer deps, missing env vars in `next.config`, stale `.next/` cache)
- Re-run

Do NOT declare success until all three pass.

---

## Step 15: Final Summary

Present this to the user:

```
## ✅ Project ready: {{PROJECT_NAME}}

**Stack installed:**
- Framework: {{FRAMEWORK}}
- Styling: {{STYLING}} + {{COMPONENT_LIB}}
- Data: {{SERVER_STATE}} (server) + {{CLIENT_STATE}} (client)
- Forms: {{FORMS}} + {{VALIDATION}}
- Testing: Vitest + Testing Library + Playwright
- Quality: ESLint + Prettier + Husky pre-commit

**Verified:**
- ✅ TypeScript compiles (strict mode)
- ✅ Lint passes
- ✅ Production build succeeds

**Next steps:**

1. `cd {{PROJECT_NAME}}`
2. `cp .env.example .env` and fill in values
3. `{{PKG_MGR}} run dev` → http://localhost:3000
4. Add your first feature: `/react-feature`
5. Read `CLAUDE.md` for the full convention guide

**Files generated:**
- 📄 `CLAUDE.md` — convention guide for future Claude sessions
- 📄 `README.md` — getting started
- 📁 `src/features/` — empty, ready for your first feature
- 📁 `src/components/ui/` — shadcn components installed
- 📁 `src/lib/`, `src/hooks/`, `src/stores/`, `src/types/`, `src/config/`

Happy building!
```

---

## Important Rules

1. **Never skip the verification step (Step 14).** Don't tell the user "done" until typecheck + lint + build all pass.
2. **Match versions to the chosen stack.** Don't install Next 14 with React 18 — use the latest stable that's mutually compatible.
3. **Don't add unnecessary deps.** Stick to the chosen stack. If the user said "no auth," don't sneak in NextAuth.
4. **Use idempotent commands.** If the user re-runs the skill, it shouldn't fail because something already exists.
5. **Always generate the CLAUDE.md.** This is the single most important deliverable for future work.
