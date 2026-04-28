# CLAUDE.md — Plugin Maintainer Notes

This file is for whoever maintains the `react-frontend-dev` plugin (currently Ashish). It captures decisions, conventions, and gotchas about how the plugin itself is built.

> **Note:** This is NOT the `CLAUDE.md` that gets generated for end users. That template lives in `templates/claude-md.tmpl`.

---

## What This Plugin Is

A Claude Code plugin distributed via GitHub. End users install it once and get 5 slash commands for full React frontend workflow — from greenfield scaffolding to brownfield audits.

**Core value prop:** AI-native React development that respects existing project conventions. Founders, agencies, and teams can drop this into any React workflow without breaking what's already there.

---

## Plugin Architecture

```
react-frontend-dev/
├── .claude-plugin/plugin.json    # Manifest — registers 5 skills
├── skills/<name>/SKILL.md        # User-invocable skills (slash commands)
├── shared/                        # Reference docs every skill reads at runtime
├── templates/                     # Code scaffolds (component, hook, CLAUDE.md)
├── README.md                      # Public-facing docs
└── CLAUDE.md                      # This file
```

**Key design decision:** Skills load reference docs from `shared/` at runtime via `Read` calls. This avoids duplicating standards across 5 SKILL.md files — single source of truth, easier to update.

---

## Skill Conventions

Every `SKILL.md` follows this structure:

1. **YAML frontmatter** — `name`, `description`, `user-invocable: true`, `argument-hint`, `allowed-tools`
2. **Persona line** — "You are a senior React engineer..."
3. **Reference docs to read** — relative paths to `shared/` files, marked CRITICAL where relevant
4. **Step 1: Parse Input** — handle the slash command argument
5. **Step 2: Discovery / Verification** — check project state before doing anything destructive
6. **Steps 3-N: The actual work**
7. **Final step: Summary** — markdown table presenting results to the user
8. **Important Rules** — bulleted list of must-do / never-do items

**Why this shape:** Long, structured prompts produce more consistent output than terse ones. The model needs explicit "always do X, never do Y" rules — it doesn't infer them well from examples alone.

---

## The "Discovery First" Pattern

Every skill that touches an existing codebase MUST run discovery before any generation. The discovery algorithm lives in `shared/project-discovery.md`.

**Why:** Generating code that doesn't match the project's existing conventions is the single biggest way an AI tool breaks a codebase. Project discovery turns a generic generator into one that produces code indistinguishable from what the team would write themselves.

If you add a new skill, it MUST reference `project-discovery.md` and run the relevant steps.

---

## Distribution

Distributed as a GitHub-installable plugin:

```bash
/plugin marketplace add AshishChikane/react-frontend-dev
/plugin install react-frontend-dev
```

The `plugin.json` registers all 5 skills under one plugin name. Users install once, get all 5 slash commands.

---

## When Adding a New Skill

1. Create `skills/<new-skill>/SKILL.md` following the convention above
2. Register it in `.claude-plugin/plugin.json` `skills` array
3. Reference relevant `shared/*.md` docs from the new skill
4. Add it to the table in `README.md`
5. Test it on a real React project (both greenfield and brownfield)

---

## When Updating Standards

The standards live in `shared/react-standards.md`. This file is the canonical reference for:
- What `/react-init` scaffolds
- What `/react-audit` checks against
- What `/react-feature` and `/react-component` generate
- What `/react-standards` documents

Updating it propagates to all 5 skills. **Version bumps to standards = minor version bump to plugin.**

---

## Things to AVOID When Maintaining

- ❌ Don't duplicate standards across SKILL.md files — reference `shared/`
- ❌ Don't add framework-specific logic outside the SKILL that needs it (no Next.js logic in `/react-component`)
- ❌ Don't break the YAML frontmatter — the plugin loader is strict
- ❌ Don't hardcode dependency versions in shared docs — use "latest stable" language and let the skills check at install time
- ❌ Don't write standards as suggestions — they should be assertive ("use X" not "you might use X")
- ❌ Don't add new shared/ files without referencing them from at least 2 skills (otherwise inline them)

---

## Gotchas Encountered

(Add here as they come up.)

- shadcn/ui requires Tailwind v3 OR v4 with specific config — the init skill has to detect which path to take
- Next.js App Router has subtle differences between v14 and v15 (params is now a Promise) — the feature skill must check version
- pnpm workspaces require slightly different commands — handle via PKG_MGR variable

---

## Roadmap

Short list of next things to build:

1. **`/react-deploy`** — One-command deploy to Vercel/Cloudflare with proper env handling
2. **`/react-migrate`** — Migrate from CRA → Vite, or Pages Router → App Router
3. **`/react-design-system`** — Generate a complete design system (tokens + base components + Storybook)
4. **`/react-perf-budget`** — Set up performance budgets + bundle analyzer + Lighthouse CI
5. Marketplace distribution at scale — `marketplace.json` like `sales-leads` plugin

---

## Repo Conventions

- Markdown files: ATX headings (`#` not underline), no trailing whitespace
- Code blocks: always specify language for syntax highlighting
- Tables: pipe-style with header separator
- File paths in prose: backticks (`src/features/`)
- Always include front-matter date when relevant

---

## License

MIT. Add `LICENSE` file before first publish.
