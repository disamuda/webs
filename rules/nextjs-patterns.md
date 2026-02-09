# Next.js Patterns

## App Router Conventions
- Every route directory gets: `page.tsx` (required), `layout.tsx` (if shared UI), `loading.tsx` (suspense fallback), `error.tsx` (error boundary)
- Use route groups `(groupName)` for logical organization without affecting URLs
- Use `generateMetadata()` for dynamic SEO on every page
- Parallel routes (`@slot`) for modals or split views when needed

## Server vs Client Components
- **Default to Server Components** — they run on the server, have zero JS bundle cost
- Add `"use client"` ONLY when the component needs:
  - Event handlers (`onClick`, `onChange`, etc.)
  - React hooks (`useState`, `useEffect`, `useRef`, etc.)
  - Browser-only APIs (`window`, `localStorage`, etc.)
- Strategy: keep Server Components as parents, push `"use client"` to the smallest leaf components
- Never import server-only code (DB, env secrets) into client components

## Data Fetching
- Fetch data in Server Components directly (async component functions)
- Use Server Actions for mutations (form submissions, state changes)
- Never use `useEffect` for initial data fetching — that's a Server Component's job
- Cache and revalidate with `revalidatePath()` or `revalidateTag()` after mutations
- Use `Suspense` boundaries with `loading.tsx` for streaming

## Layouts & Templates
- Root layout: providers (theme, auth), global styles, fonts
- Dashboard layout: sidebar nav, auth guard, subscription check
- Don't fetch data in layouts unless it's truly shared across all children

## Route Protection
- Use middleware (`middleware.ts`) for auth redirects
- Check auth in Server Components for data access control
- Never rely on client-side-only auth checks

## Performance
- Use `next/image` for all images (auto optimization)
- Use `next/font` for fonts (no layout shift)
- Dynamic imports (`next/dynamic`) for heavy client components
- Keep Client Component bundles small — split large interactive sections
