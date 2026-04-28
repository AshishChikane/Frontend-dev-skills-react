# Default Tech Stack (Greenfield Projects)

When the user runs `/react-init` and doesn't specify preferences, use this stack. These choices are opinionated, modern (2026), and what most professional React teams converge on.

---

## The Default Stack

| Layer | Choice | Why |
|---|---|---|
| **Framework** | Next.js 15 (App Router) | SSR/SSG out of the box, server components, best ecosystem. Founders almost always need SEO and dynamic routing. |
| **Language** | TypeScript (strict) | Non-negotiable. Catches bugs before runtime. |
| **Build (alt)** | Vite + TanStack Router | When user explicitly wants SPA only |
| **Styling** | Tailwind CSS v4 | Utility-first, fast iteration, small bundles, design-system friendly |
| **Components** | shadcn/ui (Radix primitives) | Owned by user (copy-paste), accessible by default, Tailwind-native |
| **Icons** | Lucide React | 1500+ icons, tree-shakeable, consistent style |
| **Client state** | Zustand | Tiny, no boilerplate, no provider hell |
| **Server state** | TanStack Query v5 | The standard for server data caching/sync |
| **Forms** | React Hook Form + Zod | Performant, type-safe, schema-validated |
| **Animation** | Framer Motion | When animation is needed; otherwise CSS transitions |
| **Tables/Data grids** | TanStack Table | Headless, composable |
| **Date handling** | date-fns | Tree-shakeable, immutable, simpler than Day.js for most needs |
| **HTTP** | Native `fetch` (with TanStack Query) | No need for axios in 2026 |
| **Auth** | Clerk OR NextAuth (ask user) | Clerk for fastest setup, NextAuth for self-hosted |
| **Database** | Postgres + Drizzle ORM | Type-safe, lightweight, edge-compatible |
| **Email** | Resend + React Email | Best DX for transactional email |
| **File uploads** | UploadThing OR direct S3 | UploadThing is fastest setup |
| **Payments** | Stripe (with `@stripe/stripe-js`) | Default for SaaS |
| **Analytics** | Vercel Analytics + PostHog | Vercel for perf, PostHog for product |
| **Error monitoring** | Sentry | Industry standard |
| **Testing (unit)** | Vitest | Fast, Jest-compatible API, ESM-native |
| **Testing (component)** | React Testing Library | The standard |
| **Testing (e2e)** | Playwright | Faster, more reliable than Cypress |
| **Linting** | ESLint 9 (flat config) + `typescript-eslint` | Wide plugin ecosystem |
| **Formatting** | Prettier | Universal |
| **Linting (alt)** | Biome | When user wants speed + zero-config |
| **Pre-commit** | Husky + lint-staged | Standard combo |
| **Package manager** | pnpm | Faster, disk-efficient. Fall back to npm if user prefers |
| **Deployment (recommended)** | Vercel | Best DX for Next.js |

---

## Alternative Stack (SPA mode)

If user wants a pure SPA (no SSR), swap:

| Default | Alternative |
|---|---|
| Next.js | Vite + React 19 |
| App Router routing | TanStack Router (file-based) |
| Next/Image | Plain `<img>` with `loading="lazy"` |
| Vercel deploy | Cloudflare Pages, Netlify, or static S3 |

---

## Required dependency map (Next.js default)

When scaffolding, install these. Versions shown are minimums; use latest at install time.

```jsonc
{
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@tanstack/react-query": "^5.0.0",
    "zustand": "^5.0.0",
    "react-hook-form": "^7.0.0",
    "zod": "^3.23.0",
    "@hookform/resolvers": "^3.0.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^2.0.0",
    "class-variance-authority": "^0.7.0",
    "lucide-react": "^0.400.0",
    "date-fns": "^3.0.0"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@types/node": "^22.0.0",
    "tailwindcss": "^4.0.0",
    "@tailwindcss/postcss": "^4.0.0",
    "postcss": "^8.0.0",
    "eslint": "^9.0.0",
    "eslint-config-next": "^15.0.0",
    "prettier": "^3.0.0",
    "prettier-plugin-tailwindcss": "^0.6.0",
    "vitest": "^2.0.0",
    "@vitejs/plugin-react": "^4.0.0",
    "@testing-library/react": "^16.0.0",
    "@testing-library/jest-dom": "^6.0.0",
    "@testing-library/user-event": "^14.0.0",
    "jsdom": "^24.0.0",
    "@playwright/test": "^1.45.0",
    "husky": "^9.0.0",
    "lint-staged": "^15.0.0"
  }
}
```

---

## Required scripts in package.json

```jsonc
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "format": "prettier --write .",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:e2e": "playwright test",
    "prepare": "husky"
  },
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css}": ["prettier --write"]
  }
}
```

---

## Why these choices over common alternatives

| Choice | Beats | Reason |
|---|---|---|
| Next.js | Remix, Astro | Largest ecosystem, founder-friendly hosting (Vercel), SSR + SSG + RSC in one |
| Tailwind | CSS-in-JS (Emotion, Styled) | Better runtime perf, no FOUC, tooling support, smaller bundles |
| shadcn/ui | MUI, Chakra, Mantine | User owns the components — can customize without fighting the library |
| Zustand | Redux, Jotai | Smallest API, no provider, no actions/reducers, great DX |
| TanStack Query | Apollo, SWR | Best caching, mutation handling, dev tools |
| Drizzle | Prisma | Lighter, edge-compatible, SQL-first (less magic) |
| Vitest | Jest | Faster, ESM-native, same API |
| Playwright | Cypress | Faster, multi-browser, more reliable, better debugging |
| pnpm | npm, yarn | Strict dependency resolution catches bugs, faster, less disk |

---

## Customization at init

Before scaffolding, ALWAYS ask the user (with these defaults pre-selected):

1. **Routing:** Next.js App Router (default) | Vite + TanStack Router | Vite + React Router
2. **Auth:** None (default) | Clerk | NextAuth | Supabase Auth
3. **Database:** None (default) | Postgres + Drizzle | Postgres + Prisma | Supabase | MongoDB
4. **Component library:** shadcn/ui (default) | Headless only | MUI | Chakra | Mantine
5. **State management:** Zustand (default) | Jotai | Redux Toolkit | Context only
6. **Linting:** ESLint + Prettier (default) | Biome
7. **Package manager:** pnpm (default) | npm | yarn | bun
8. **Deploy target:** Vercel (default) | Netlify | Cloudflare | Self-host

Confirm the full list before installing anything.
