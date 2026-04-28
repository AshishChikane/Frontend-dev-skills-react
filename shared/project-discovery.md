# Project Discovery — Detect Existing React Project Conventions

**This is the most important phase of any skill in this plugin.** Before generating a single line of code in an existing project, you MUST understand what's already there. Generating code that doesn't match the project's existing patterns is the #1 way to break a codebase.

This document is referenced by every skill. Run all relevant steps before any code generation in brownfield mode.

---

## Step 1: Detect Project State (Greenfield vs Brownfield)

Run these checks in parallel:

1. Check if `package.json` exists in the current working directory
2. Check if `node_modules/` exists
3. Check if `src/` or `app/` directory exists
4. Check if `.git/` exists

**Decision:**
- **Greenfield:** No `package.json` → ask user for project name, then run `/react-init` flow
- **Brownfield:** `package.json` exists → run full discovery below before any generation
- **Ambiguous:** `package.json` exists but no React deps → confirm with user before proceeding

---

## Step 2: Read Core Config Files

Read these files (use `Read` tool, in parallel):

| File | What to extract |
|---|---|
| `package.json` | Framework (next/vite/cra), React version, TS or JS, all deps + devDeps, scripts |
| `tsconfig.json` | Strict mode? Path aliases (`@/*`)? JSX setting? |
| `next.config.{js,ts,mjs}` | App Router vs Pages Router, image domains, experimental flags |
| `vite.config.{js,ts}` | Plugins, aliases, env handling |
| `tailwind.config.{js,ts}` | Custom theme, colors, fonts, plugins |
| `postcss.config.{js,mjs}` | Tailwind v3 vs v4 detection |
| `eslint.config.{js,mjs}` or `.eslintrc.*` | Rules, plugins, import order |
| `.prettierrc*` or `prettier.config.*` | Formatting rules (tabs/spaces, semis, quote style) |
| `biome.json` | If using Biome instead of ESLint+Prettier |
| `.gitignore` | What's excluded |
| `CLAUDE.md` or `STANDARDS.md` | Explicit project rules — ALWAYS respect these over our defaults |

If a file doesn't exist, that's a signal too — note it and continue.

---

## Step 3: Detect the Stack

Build a stack profile from `package.json` deps:

| Category | Detect by presence of |
|---|---|
| **Framework** | `next` → Next.js. `vite` + `react` → Vite. `react-scripts` → CRA (legacy). `@remix-run/*` → Remix. `@tanstack/react-router` → TanStack Router |
| **Routing** | `next` (built-in), `react-router-dom`, `@tanstack/react-router`, `wouter` |
| **Styling** | `tailwindcss` (check version), `@emotion/*`, `styled-components`, `sass`, CSS modules (no dep, just `.module.css` files) |
| **Component library** | `@radix-ui/*` + `class-variance-authority` → shadcn/ui. `@mui/material` → MUI. `@chakra-ui/*` → Chakra. `antd` → Ant Design. `@mantine/*` → Mantine |
| **State (client)** | `zustand`, `jotai`, `@reduxjs/toolkit`, `recoil`, `valtio`, or none (Context only) |
| **State (server)** | `@tanstack/react-query`, `swr`, `@apollo/client`, `urql`, `redux-toolkit/query` |
| **Forms** | `react-hook-form`, `formik`, `@tanstack/react-form` |
| **Validation** | `zod`, `yup`, `valibot`, `joi` |
| **Testing** | `vitest`, `jest`, `@testing-library/react`, `playwright`, `cypress` |
| **Auth** | `next-auth`/`@auth/*`, `@clerk/*`, `@supabase/*`, `firebase`, custom |
| **Data layer** | `prisma`, `drizzle-orm`, `@supabase/*`, `mongoose`, REST/fetch |
| **Linting** | `eslint`, `@biomejs/biome`, `prettier` |

Save the detected stack to memory for the duration of the session — every subsequent generation step must respect it.

---

## Step 4: Infer Folder Structure & Naming

Use `Glob` and `Read` (parallel) to understand:

### Folder layout
List the top 3 levels of the source tree:
- `Glob` `src/**/*` and `app/**/*` (limit ~50 entries)
- Identify the structure pattern:
  - **Feature-based:** `src/features/{name}/{components,hooks,api}` or `src/modules/{name}/`
  - **Type-based:** `src/{components,hooks,utils,pages}/`
  - **Next.js App Router:** `app/{route}/page.tsx` co-located components
  - **Next.js Pages Router:** `pages/`, separate `components/`
  - **Domain-driven:** `src/domain/{entity}/`

### File & folder naming
Sample 5-10 component files and check:
- File name case: `PascalCase.tsx` vs `kebab-case.tsx` vs `camelCase.tsx`
- Folder case: `PascalCase/` vs `kebab-case/` vs `camelCase/`
- Index file usage: `index.tsx` re-exports vs direct imports
- Co-location: tests/styles next to component vs separate folders

### Component patterns
Read 3-5 representative components and identify:
- **Function vs arrow:** `function Foo()` vs `const Foo = () =>`
- **Default vs named export:** `export default` vs `export const`
- **Props typing:** `interface FooProps` vs `type FooProps` vs inline
- **Children handling:** `PropsWithChildren`, explicit `children: ReactNode`, or `children?: ReactNode`
- **forwardRef usage:** any wrapping components in `forwardRef`?
- **Class composition:** raw `className`, `clsx`, `cn` (tailwind-merge), `cva`
- **State patterns:** `useState` only, custom hooks for everything, or mixed
- **Side effects:** plain `useEffect` vs custom hooks (`useMount`, `useDebounce`, etc.)

### Import patterns
Check 5 files for import order:
- React first? Third-party first? Path aliases (`@/`)?
- Sorted alphabetically? Grouped?
- Absolute vs relative imports

---

## Step 5: Detect Quality Gates

Check for:
- **Pre-commit hooks:** `.husky/`, `lint-staged` in `package.json`
- **CI:** `.github/workflows/`, `.gitlab-ci.yml`, `circleci/`
- **Test runner config:** `vitest.config.*`, `jest.config.*`, `playwright.config.*`
- **Type checking script:** `tsc --noEmit` in `package.json` scripts
- **Build script:** what `npm run build` does

This tells you what gates your code MUST pass before being accepted.

---

## Step 6: Build the Discovery Report

Before generating ANY code, present a discovery summary to the user:

```
## Project Discovery Complete

**Stack detected:**
- Framework: Next.js 14 (App Router) + TypeScript (strict)
- Styling: Tailwind v3 + shadcn/ui (12 components installed)
- State: Zustand (2 stores) + TanStack Query
- Forms: React Hook Form + Zod
- Testing: Vitest + Testing Library
- Linting: ESLint + Prettier (semis: false, quotes: single)

**Conventions detected:**
- Folder structure: Feature-based (`src/features/{name}/`)
- File naming: kebab-case (`user-profile.tsx`)
- Component naming: PascalCase exports, named (no default)
- Props: `type FooProps = {...}` inline above component
- Class composition: `cn()` from `@/lib/utils`
- Import aliases: `@/*` → `src/*`

**Quality gates:**
- Pre-commit: lint + typecheck via husky + lint-staged
- CI: GitHub Actions runs build + test on every PR

**I'll follow all of these conventions when generating code. Conflicts with my defaults will favor your conventions.**

Proceed? [y/n]
```

Only after the user confirms (or in autonomous mode, after presenting) should you start generating code.

---

## Step 7: When Conventions Conflict With Standards

If the project's existing conventions conflict with our recommended standards (e.g., they use class components, or no TypeScript, or a deprecated pattern):

1. **Follow the project's conventions** for the immediate task — don't introduce inconsistency
2. **Note the conflict** in the final summary
3. **Suggest a migration path** as a separate, opt-in recommendation — never silently "fix" things

Example:
> Note: This project uses default exports (`export default Foo`). I followed that pattern. Modern React projects increasingly prefer named exports for better refactor safety and tree-shaking. If you want to migrate, I can do that as a separate task — but it's safe to keep as-is.

---

## Anti-patterns — Things NOT to do

- ❌ Don't introduce a new dependency without checking if a similar one is already installed
- ❌ Don't change the framework version, even patch
- ❌ Don't reorganize existing files unless explicitly asked
- ❌ Don't add a state management library if the project doesn't use one — use Context first
- ❌ Don't add Tailwind classes to a project that uses CSS modules
- ❌ Don't add tests in a folder that doesn't have any existing tests, unless the user asked
- ❌ Don't write a `.eslintrc` to "fix" lint issues — fix the code
- ❌ Don't use `any` to silence TypeScript errors — fix the type
