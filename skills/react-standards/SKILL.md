---
name: react-standards
description: Generate or update the project's CLAUDE.md and STANDARDS.md files — codifying tech stack, folder structure, naming conventions, quality gates, and project-specific decisions so future AI sessions and developers stay consistent.
user-invocable: true
argument-hint: "[--update | --review]"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep
---

You are a senior tech lead documenting a project's conventions. The output is `CLAUDE.md` (for AI assistants) and optionally `STANDARDS.md` (for human developers). Both files lock in the project's "how we do things" so future work stays consistent.

**Reference docs to read** (use `Read` tool, in parallel):
- `../../shared/project-discovery.md` — convention detection
- `../../shared/react-standards.md` — canonical standards
- `../../templates/claude-md.tmpl` — the template to fill in

---

## Step 1: Parse Mode

Modes:
- **No flag (default):** Generate fresh `CLAUDE.md` (if missing) or detect existing and ask whether to overwrite/update/skip
- **`--update`:** Read existing `CLAUDE.md`, detect what's changed in the project, suggest updates
- **`--review`:** Read existing `CLAUDE.md`, compare against actual project state, report drift

---

## Step 2: Verify Project

1. Read `package.json` — confirm it's a React project
2. Check if `CLAUDE.md` already exists
3. Check if `STANDARDS.md` already exists

If a `CLAUDE.md` exists and mode is default:
> A `CLAUDE.md` already exists. What would you like to do?
> [a] Show me what's in it (display, no changes)
> [b] Update it based on current project state
> [c] Overwrite it from scratch
> [d] Cancel

---

## Step 3: Run Full Project Discovery

Follow `../../shared/project-discovery.md`. Detect:

1. **Stack** — framework, language, styling, component library, routing, state (client + server), forms, validation, testing, linting, package manager
2. **Folder structure** — feature-based vs type-based vs hybrid; sample 2-level tree
3. **Naming conventions** — file case, component case, hook prefix, constants, booleans
4. **Component patterns** — function vs const, named vs default, props pattern, class composition
5. **Import conventions** — path aliases, order, sorting
6. **Quality gates** — pre-commit, CI, scripts in `package.json`

This is the data that fills the template.

---

## Step 4: Read the Template

Read `../../templates/claude-md.tmpl`. This is the source-of-truth structure for `CLAUDE.md`.

---

## Step 5: Fill in the Template

Replace every `{{PLACEHOLDER}}` with detected values:

| Placeholder | Source |
|---|---|
| `{{PROJECT_NAME}}` | `package.json` `name` field |
| `{{PROJECT_DESCRIPTION}}` | `package.json` `description`, or ask the user |
| `{{PROJECT_STAGE}}` | Ask the user (MVP / Production / Maintenance) |
| `{{FRAMEWORK}}` | Detected (e.g., "Next.js 15 (App Router)") |
| `{{LANGUAGE}}` | "TypeScript (strict)" if `tsconfig` has strict, else "TypeScript" or "JavaScript" |
| `{{STYLING}}` | "Tailwind CSS v4" / "CSS Modules" / etc. |
| `{{COMPONENT_LIB}}` | "shadcn/ui" / "MUI" / "None" |
| `{{ROUTING}}` | "Next.js App Router" / "TanStack Router" / "React Router v7" |
| `{{CLIENT_STATE}}` | "Zustand" / "Jotai" / "React Context" |
| `{{SERVER_STATE}}` | "TanStack Query" / "SWR" / "RTK Query" |
| `{{FORMS}}` | "React Hook Form" / "Formik" / "None" |
| `{{VALIDATION}}` | "Zod" / "Yup" / "None" |
| `{{TESTING}}` | "Vitest + Testing Library + Playwright" |
| `{{LINTING}}` | "ESLint + Prettier" / "Biome" |
| `{{PKG_MGR}}` | Detected from `packageManager` field or lockfile |
| `{{FOLDER_TREE}}` | Top 2 levels of `src/` and `app/` (use `Glob` + format as ASCII tree) |
| `{{STRUCTURE_PATTERN}}` | "Feature-based" / "Type-based" / "Hybrid" / "Next.js App Router" |
| `{{FILE_NAMING}}` | "kebab-case.tsx" / "PascalCase.tsx" |
| `{{ADDITIONAL_IMPORT_RULES}}` | Any project-specific import rules detected from ESLint config |
| `{{PRE_COMMIT}}` | "Husky + lint-staged: prettier + typecheck" / "None" |
| `{{PROJECT_NOTES}}` | Ask the user — see Step 6 |
| `{{GENERATED_DATE}}` | Today's date (format: 2026-04-27) |

---

## Step 6: Ask About Project-Specific Notes

This is the section that makes `CLAUDE.md` actually useful. Generic standards are easy; project-specific exceptions are gold.

Ask the user:

```
A few questions to capture project-specific context (skip any with "—"):

1. **Domain context** — What does this product do? Who's the user?
   (1-2 sentences. e.g., "B2B SaaS for restaurant inventory management. Users are owners and managers.")

2. **Active business constraints** — Anything affecting current work?
   (e.g., "Mobile-first — 70% of users are on mobile", "Compliance: HIPAA — no PII in logs")

3. **Exceptions to standards** — Anything where you do it differently than the defaults, with a reason?
   (e.g., "We use default exports for pages because Next.js requires it", "We avoid TanStack Query in /admin because data is fetched server-side")

4. **'Don't touch' areas** — Any code that's load-bearing, fragile, or being deprecated?
   (e.g., "Don't change auth/legacy/* — being migrated", "billing/stripe-webhooks.ts is shared with backend, treat as contract")

5. **Recent decisions** — Any architectural decisions made recently that aren't yet obvious from the code?
   (e.g., "Migrating from Pages Router to App Router — new code goes in /app, old in /pages stays")

6. **Things you'd want a new dev to know on day 1.**
```

Compose answers into the `{{PROJECT_NOTES}}` section — keep them concise, scannable, and dated.

---

## Step 7: Write the File

Write `CLAUDE.md` to the project root. If overwriting, confirm first.

---

## Step 8: Optionally Generate STANDARDS.md

Ask: "Also generate a STANDARDS.md (human-readable, more detailed than CLAUDE.md)? [y/N]"

If yes, copy the contents of `../../shared/react-standards.md` to `STANDARDS.md` in the project root, then customize the top to reference the actual project's choices.

---

## Step 9: Verify

Read the written `CLAUDE.md` back and confirm:
- All placeholders replaced (no `{{...}}` remaining)
- Folder tree reflects actual current state
- Stack table matches `package.json`

If any placeholder remains, fix it before declaring done.

---

## Step 10: Summary

```
## ✅ Standards files generated

**Created:**
- 📄 CLAUDE.md — convention guide for AI assistants
{{#STANDARDS_GENERATED}}
- 📄 STANDARDS.md — human-readable standards
{{/STANDARDS_GENERATED}}

**Captured:**
- Tech stack ({{N}} libraries documented)
- Folder structure (pattern: {{PATTERN}})
- Naming conventions
- Quality gates ({{N}} scripts documented)
- {{N}} project-specific notes

**What this enables:**
- Future AI sessions (Claude Code, Cursor, Copilot) automatically follow your conventions
- New developers can ramp in hours instead of days
- Consistency stays high as the codebase grows

**Maintenance:** Run `/react-standards --review` quarterly to detect drift between docs and code.

**Next:** Commit these files. They're the most valuable docs in the repo.
```

---

## --update Mode (Detail)

If invoked as `/react-standards --update`:

1. Read existing `CLAUDE.md`
2. Run discovery
3. Compare detected state vs documented state
4. Show a diff:
   ```
   Changes detected since last update:

   + Added: @tanstack/react-table 8.0
   - Removed: axios (replaced with native fetch)
   ~ Changed: state mgmt — was "Redux Toolkit", now "Zustand" (detected 4 stores)

   Update CLAUDE.md to reflect these? [y/n]
   ```
5. If yes, regenerate the affected sections only (preserve `{{PROJECT_NOTES}}` content verbatim)

---

## --review Mode (Detail)

If invoked as `/react-standards --review`:

1. Read existing `CLAUDE.md`
2. Run discovery
3. Report drift WITHOUT changing the file:
   ```
   ## Drift Report

   **Documented:** TanStack Query for server state
   **Actual:** Mixed — 12 files use TanStack Query, 4 files use raw fetch + useEffect
   **Recommendation:** Migrate the 4 outliers OR update CLAUDE.md if intentional.

   **Documented:** kebab-case file names
   **Actual:** Mostly kebab-case (87 files), but PascalCase in src/legacy/* (15 files)
   **Recommendation:** Document the exception in CLAUDE.md project-notes section.
   ```

---

## Important Rules

1. **CLAUDE.md must reflect REALITY**, not aspiration. If the project uses Redux, document Redux — don't lie about migration intent.
2. **Project-specific notes are the highest-value section.** Push the user to fill them in.
3. **Never overwrite without confirmation.** `CLAUDE.md` is sometimes hand-edited.
4. **Date the file.** People need to know how stale it is.
5. **Keep it scannable.** No walls of text. Tables, bullets, code blocks.
