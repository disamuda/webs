# FitAI — AI Workout Generation & Progress Tracking SaaS

## Project Overview
SaaS platform that uses AI to generate personalized workout plans and tracks training progress over time. Users set goals, receive AI-generated programs, log workouts, and see analytics on their progress.

## Tech Stack
- **Framework:** Next.js 14+ (App Router, Server Components, Server Actions)
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS + shadcn/ui component library
- **Database:** PostgreSQL via Supabase (auth, DB, storage, realtime)
- **ORM:** Prisma
- **AI:** Vercel AI SDK + OpenAI API (GPT-4)
- **Payments:** Stripe (subscriptions)
- **Deployment:** Vercel
- **Testing:** Vitest + Playwright (e2e)
- **Validation:** Zod

## Project Structure
```
src/
├── app/                    # Next.js App Router pages & layouts
│   ├── (auth)/             # Auth routes (login, signup, forgot-password)
│   ├── (dashboard)/        # Protected app routes
│   │   ├── workouts/       # Workout plans & generation
│   │   ├── progress/       # Progress tracking & analytics
│   │   ├── exercises/      # Exercise library
│   │   └── settings/       # User settings & subscription
│   ├── api/                # API routes
│   └── layout.tsx          # Root layout
├── components/
│   ├── ui/                 # shadcn/ui primitives (Button, Card, etc.)
│   ├── forms/              # Form components
│   ├── charts/             # Progress charts & visualizations
│   └── workout/            # Workout-specific components
├── lib/
│   ├── ai/                 # AI prompt templates & generation logic
│   ├── db/                 # Prisma client & queries
│   ├── stripe/             # Stripe helpers
│   ├── validators/         # Zod schemas
│   └── utils.ts            # Shared utilities
├── hooks/                  # Custom React hooks
├── types/                  # Shared TypeScript types
└── config/                 # App configuration constants
```

## Key Domain Concepts
- **User** — authenticated user with profile, goals, subscription tier
- **WorkoutPlan** — AI-generated multi-week training program
- **Workout** — single training session within a plan
- **Exercise** — individual exercise (from library or custom)
- **Set** — weight × reps for an exercise in a workout
- **ProgressLog** — recorded completion of a workout with actual performance
- **Goal** — user-defined fitness goal (strength, muscle gain, weight loss, etc.)

## AI Agent Rules
Before writing any code, read the relevant rule files:

| Rule | File | When to read |
|------|------|-------------|
| Coding Standards | [rules/coding-standards.md](rules/coding-standards.md) | Always |
| Next.js Patterns | [rules/nextjs-patterns.md](rules/nextjs-patterns.md) | Pages, layouts, routing, data fetching |
| Database Patterns | [rules/database-patterns.md](rules/database-patterns.md) | Schema, queries, migrations |
| AI Integration | [rules/ai-integration.md](rules/ai-integration.md) | Workout generation, AI features |
| UI Patterns | [rules/ui-patterns.md](rules/ui-patterns.md) | Components, styling, responsiveness |
| API Patterns | [rules/api-patterns.md](rules/api-patterns.md) | API routes, server actions, validation |
| Testing | [rules/testing-patterns.md](rules/testing-patterns.md) | Writing or modifying tests |

## Critical Rules (Always Follow)
1. **TypeScript strict** — no `any`, no `as` casts unless unavoidable (comment why)
2. **Server-first** — default to Server Components; only add `"use client"` when needed
3. **Validate everything** — all user input validated with Zod before processing
4. **Handle errors** — never swallow errors; use Result pattern or try/catch with proper user feedback
5. **No secrets in code** — all keys in `.env.local`, accessed via `process.env`
6. **Mobile-first** — design for mobile, scale up to desktop
