# {{FEATURE_NAME}}

{{FEATURE_DESCRIPTION}}

## Structure

- `components/` — UI components for this feature
- `hooks/` — feature-specific hooks
- `api/` — data fetching (queries + mutations)
- `lib/` — pure utility functions
- `types.ts` — TypeScript types
- `schemas.ts` — Zod validation schemas
- `constants.ts` — feature constants

## Public API

The following are intended for use by other features (re-exported from `index.ts`):

- `{{PUBLIC_EXPORTS}}`

Internal components/hooks should be imported via the full path, not from `index.ts`.
