# Database Patterns

## Prisma Schema Conventions
- Model names: `PascalCase` singular (e.g., `User`, `WorkoutPlan`, `Exercise`)
- Field names: `camelCase`
- Always include: `id` (cuid), `createdAt`, `updatedAt` on every model
- Use `@relation` explicitly — never rely on implicit relations
- Add `@@index` for fields used in WHERE/ORDER BY queries
- Use enums for fixed sets (e.g., `MuscleGroup`, `Difficulty`, `GoalType`)

## Prisma Client
- Single shared instance in `src/lib/db/prisma.ts` (with global dev cache pattern)
- Never import Prisma client in client components
- Wrap complex queries in repository functions in `src/lib/db/` (e.g., `workout-queries.ts`)

```ts
// src/lib/db/prisma.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

## Query Patterns
- Always `select` only needed fields — avoid `include` that pulls entire relations
- Use pagination: `take` + `cursor` for infinite scroll, `take` + `skip` for pages
- Wrap related writes in `prisma.$transaction()`
- Return plain objects from query functions (not Prisma models directly to components)

## Supabase Auth
- Use `@supabase/ssr` for auth in Next.js (not the old `@supabase/auth-helpers-nextjs`)
- Create Supabase client per-request in Server Components and Route Handlers
- Use Supabase auth for signup/login, Prisma for all other data
- Store Supabase `auth.uid` as `User.id` in Prisma to link auth ↔ data

## Migrations
- Run `npx prisma migrate dev --name descriptive-name` for schema changes
- Never edit migration files after they're created
- Seed data in `prisma/seed.ts` for development (exercise library, test users)

## Row-Level Security
- Always filter queries by `userId` — never trust client-provided IDs
- Verify ownership in every query: `where: { id: itemId, userId: currentUserId }`
