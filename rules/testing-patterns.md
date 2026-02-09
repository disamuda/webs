# Testing Patterns

## Test Stack
- **Unit/Integration:** Vitest + React Testing Library
- **E2E:** Playwright
- **Test files:** co-located next to source — `component.test.tsx` beside `component.tsx`

## What to Test
**Always test:**
- Zod validation schemas (edge cases, invalid input)
- Server Actions (auth check, validation, DB interaction)
- Utility functions and business logic
- AI prompt builders (ensure correct output format)
- Critical user flows E2E (signup → generate workout → log progress)

**Skip testing:**
- Pure UI layout (use Storybook or visual regression if needed later)
- Third-party library behavior
- Prisma queries themselves (test the functions that use them)

## Unit Test Pattern
```ts
import { describe, it, expect } from "vitest";
import { createWorkoutSchema } from "@/lib/validators/workout";

describe("createWorkoutSchema", () => {
  it("accepts valid input", () => {
    const result = createWorkoutSchema.safeParse({ name: "Push Day", daysPerWeek: 4 });
    expect(result.success).toBe(true);
  });

  it("rejects missing name", () => {
    const result = createWorkoutSchema.safeParse({ daysPerWeek: 4 });
    expect(result.success).toBe(false);
  });
});
```

## E2E Test Pattern
```ts
import { test, expect } from "@playwright/test";

test("user can generate a workout plan", async ({ page }) => {
  await page.goto("/login");
  // ... login flow
  await page.goto("/workouts/new");
  await page.fill('[name="goal"]', "Build muscle");
  await page.click('button[type="submit"]');
  await expect(page.locator("h1")).toContainText("Your Workout Plan");
});
```

## Mocking
- Mock Prisma with `vitest-mock-extended` for unit tests
- Mock AI API calls — never hit real OpenAI in tests
- Mock Supabase auth with a test helper that returns fake sessions
- Use `msw` (Mock Service Worker) for API mocking in integration tests

## Running Tests
- `npm run test` — run Vitest in watch mode
- `npm run test:ci` — run Vitest once (CI)
- `npm run test:e2e` — run Playwright
- Tests must pass before merging — enforce in CI
