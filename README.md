# React Frontend Dev — AI-Native React Skill for Claude Code

A Claude Code plugin that turns any founder, owner, or engineer into a React frontend team. Scaffolds new projects, adds features to existing ones, generates components matching project conventions, audits codebases, and locks in standards — all with one import.

**Works on:**
- ✅ Greenfield projects (scaffolds the full modern stack)
- ✅ Brownfield / existing projects (detects conventions, never breaks existing flow)

---

## What's in the box

5 user-invocable skills that compose into a complete React workflow.

| Skill | When to use | Example |
|---|---|---|
| **`/react-init`** | Starting a new React project from zero | `/react-init my-saas` |
| **`/react-feature`** | Adding a feature to any React project | `/react-feature billing` |
| **`/react-component`** | Generating a single component | `/react-component PricingCard` |
| **`/react-audit`** | Auditing an existing React codebase | `/react-audit` |
| **`/react-standards`** | Documenting / locking in project conventions | `/react-standards` |

---

## Install

### From GitHub (recommended)

```bash
# In Claude Code:
/plugin marketplace add AshishChikane/react-frontend-dev
/plugin install react-frontend-dev
```

### Manual install

```bash
# Personal (available in all projects):
cp -r skills/* ~/.claude/skills/

# Or project-level (one project):
mkdir -p .claude/skills
cp -r skills/* .claude/skills/
```

Then restart Claude Code.

---

## The Default Stack (for greenfield)

Modern, opinionated, what most professional React teams converge on in 2026:

| Layer | Choice |
|---|---|
| Framework | **Next.js 15** (App Router) — or Vite + TanStack Router for SPA |
| Language | **TypeScript** (strict mode) |
| Styling | **Tailwind CSS v4** + **shadcn/ui** |
| Client state | **Zustand** |
| Server state | **TanStack Query v5** |
| Forms | **React Hook Form** + **Zod** |
| Testing | **Vitest** + **Testing Library** + **Playwright** |
| Quality | **ESLint** + **Prettier** + **Husky** + **lint-staged** |
| Package manager | **pnpm** |

Every choice above can be swapped at init time. See [`shared/stack-defaults.md`](./shared/stack-defaults.md) for full rationale.

---

## How It Protects Existing Projects

The most dangerous AI tool is one that doesn't read your code before writing. Every skill in this plugin runs **Project Discovery** before generating anything in an existing project.

**Project Discovery detects:**
- Framework (Next/Vite/CRA), TypeScript version, all deps
- Styling approach (Tailwind, CSS-in-JS, CSS modules)
- State management (Zustand, Redux, Jotai, Context)
- File naming convention (kebab-case vs PascalCase)
- Component declaration style (`function` vs `const`, named vs default)
- Class composition (`cn()`, `clsx`, `cva`, raw)
- Folder structure (feature-based, type-based, App Router)
- Quality gates (pre-commit hooks, CI)
- Existing `CLAUDE.md` / `STANDARDS.md` rules

Then it **generates code matching your project, not our defaults.** If the project uses default exports, you get default exports. If it uses `interface` over `type`, you get `interface`. The project's choices ALWAYS win.

---

## Usage Examples

### Scaffold a new SaaS

```
/react-init my-saas
```

The skill walks you through 8 quick choices (or accepts all defaults), then scaffolds:
- Next.js 15 + TypeScript + Tailwind v4 + shadcn/ui
- Folder structure (`src/features/`, `src/components/`, `src/lib/`, etc.)
- TanStack Query + Zustand providers
- Vitest + Playwright pre-configured
- ESLint + Prettier + Husky pre-commit
- `CLAUDE.md` + `README.md` + `.env.example`
- Verifies `typecheck + lint + build` all pass before declaring done

### Add a feature to an existing project

```
/react-feature billing
```

The skill:
1. Detects your project's conventions
2. Asks what the feature should do (routes, actions, data model, integrations)
3. Generates a feature module that matches your existing patterns:
   - Components, hooks, API layer, Zod schemas, types, tests
   - Routes wired into your router
   - Loading + error + empty + success states for all data
4. Runs typecheck + lint + tests
5. Tells you what to manually verify in the browser

### Generate a single component

```
/react-component PricingCard "card with title, price, features list, and CTA"
```

The skill:
1. Detects file naming, export style, prop pattern, class composition from existing components
2. Picks the right pattern (variant-based, compound, data-fetching, form, or standard)
3. Writes the component + optional test
4. Runs typecheck + lint

### Audit an existing codebase

```
/react-audit
```

Generates an interactive HTML report covering 8 categories (66 checks):
- TypeScript safety (`any` usage, strict mode, `as` casts)
- Component patterns (size, useEffect misuse, server data in useState)
- Accessibility (semantic HTML, labels, focus rings, jsx-a11y)
- Performance (image opt, code splitting, premature memoization)
- Data fetching & state (loading/error/empty states, query keys)
- Folder structure (cross-feature imports, barrels, path aliases)
- Testing (coverage, queries by role, E2E)
- Code quality (lint, format, pre-commit, deps, vulns)

Output: prioritized findings (Critical / High / Medium / Low), each with the exact code change to fix it.

### Lock in your conventions

```
/react-standards
```

Generates a `CLAUDE.md` that documents your project's stack, folder structure, naming, and rules. Future AI sessions (Claude Code, Cursor, Copilot) automatically respect it. New developers can ramp in hours instead of days.

---

## What "Don't Break Existing Flow" Actually Means

Concrete guarantees for brownfield projects:

- ❌ Never changes the framework version (not even patch)
- ❌ Never adds a new dependency without asking
- ❌ Never reorganizes existing files as a side effect
- ❌ Never converts JS to TS unless explicitly asked
- ❌ Never silently "fixes" patterns it considers outdated
- ✅ Always reads `CLAUDE.md` / `STANDARDS.md` first
- ✅ Always matches existing file/folder naming
- ✅ Always matches existing component patterns
- ✅ Always reports conflicts between your conventions and our standards
- ✅ Always runs typecheck + lint + test before declaring done

---

## Plugin Structure

```
react-frontend-dev/
├── .claude-plugin/
│   └── plugin.json                 # Plugin manifest
├── skills/
│   ├── react-init/SKILL.md         # /react-init
│   ├── react-feature/SKILL.md      # /react-feature
│   ├── react-component/SKILL.md    # /react-component
│   ├── react-audit/
│   │   ├── SKILL.md                # /react-audit
│   │   └── templates/
│   │       └── audit-report.html
│   └── react-standards/SKILL.md    # /react-standards
├── shared/                          # Referenced by all skills
│   ├── project-discovery.md         # How to detect existing conventions
│   ├── react-standards.md           # Canonical coding standards
│   ├── stack-defaults.md            # Default tech stack + rationale
│   ├── component-patterns.md        # Pattern library + anti-patterns
│   └── folder-structure.md          # Feature-based folder structure
├── templates/                       # Code scaffolds
│   ├── component.tsx.tmpl
│   ├── hook.ts.tmpl
│   ├── claude-md.tmpl               # Generated CLAUDE.md template
│   └── feature.tmpl/
│       ├── feature-readme.md
│       └── api-query-keys.ts.tmpl
├── README.md                        # This file
└── CLAUDE.md                        # Plugin maintainer notes
```

---

## Reference Docs (For Power Users)

These live in `shared/` and are read by every skill at runtime. You can also read them yourself:

- **[`react-standards.md`](./shared/react-standards.md)** — the canonical "how we write React" guide (15 sections covering TS, components, hooks, styling, data, forms, routing, a11y, perf, testing, quality, security)
- **[`stack-defaults.md`](./shared/stack-defaults.md)** — every default choice with rationale + alternatives + dep version map
- **[`component-patterns.md`](./shared/component-patterns.md)** — 10 ready-to-copy patterns + 5 anti-patterns to avoid
- **[`folder-structure.md`](./shared/folder-structure.md)** — feature-based folder anatomy + decision tree for "where does this file go?"
- **[`project-discovery.md`](./shared/project-discovery.md)** — the detection algorithm every skill runs first

---

## Why This Exists

Frontend development has converged enough that the same 12 questions get asked at the start of every project:
- "Should I use Next.js or Vite?"
- "How should I structure folders?"
- "Where do hooks live?"
- "How should I handle loading states?"
- "What testing setup?"

This plugin answers all of them with opinionated, modern defaults — and then enforces those answers consistently across every component, every feature, every audit. Founders ship faster. Teams stay consistent. Codebases don't rot.

---

## Contributing

PRs welcome. Areas where help is especially appreciated:

- Stack-specific patterns (Remix, TanStack Start, Astro)
- More component patterns (data tables, charts, dashboards)
- Better audit detection (perf budgets, bundle analysis)
- More language support in generated docs

Open an issue or PR.

---

## License

MIT — see [LICENSE](LICENSE) (add when publishing).

---

## Author

**Ashish Chikane** — building AI-native developer tools.

If this saves you time, ⭐ the repo and share it with another founder.
