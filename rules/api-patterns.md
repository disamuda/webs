# API Patterns

## Server Actions vs API Routes
- **Server Actions** (preferred): for form submissions, mutations triggered by UI
- **API Routes**: for webhooks (Stripe), external integrations, or when you need specific HTTP methods/headers
- Never expose Server Actions that bypass auth — always verify session first

## Server Action Structure
```ts
"use server";

import { z } from "zod";
import { getAuthUser } from "@/lib/auth";
import { prisma } from "@/lib/db/prisma";

const schema = z.object({ /* ... */ });

export async function createWorkout(formData: FormData) {
  // 1. Auth check
  const user = await getAuthUser();
  if (!user) throw new Error("Unauthorized");

  // 2. Validate input
  const parsed = schema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) return { success: false, error: parsed.error.flatten() };

  // 3. Business logic
  const workout = await prisma.workout.create({ data: { ...parsed.data, userId: user.id } });

  // 4. Revalidate & return
  revalidatePath("/workouts");
  return { success: true, data: workout };
}
```

## API Route Structure
```ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";

export async function POST(req: NextRequest) {
  try {
    const body = await req.json();
    const parsed = schema.safeParse(body);
    if (!parsed.success) {
      return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
    }
    // ... logic
    return NextResponse.json({ data: result }, { status: 200 });
  } catch (error) {
    console.error("[API_ROUTE_NAME]", error);
    return NextResponse.json({ error: "Internal server error" }, { status: 500 });
  }
}
```

## Validation
- Validate ALL input with Zod — request bodies, query params, form data
- Define schemas in `src/lib/validators/` — reuse across client forms and server
- Schema naming: `createWorkoutSchema`, `updateProfileSchema`
- Use `.transform()` for sanitization (trim strings, normalize emails)

## Auth Pattern
- Create `getAuthUser()` helper that returns typed user or null
- Call at the top of every Server Action and protected API route
- Return 401 for unauthenticated, 403 for unauthorized (wrong user/tier)

## Response Format
- Success: `{ success: true, data: T }`
- Error: `{ success: false, error: string | ZodError }`
- Keep consistent across all endpoints

## Rate Limiting
- Apply rate limiting to AI generation endpoints
- Apply rate limiting to auth endpoints (login, signup)
- Use sliding window pattern with Upstash Redis or `next-rate-limit`
