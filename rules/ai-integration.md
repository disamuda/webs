# AI Integration Patterns

## Vercel AI SDK Setup
- Use `ai` package with `@ai-sdk/openai` provider
- AI calls happen server-side only (Server Actions or API routes)
- Use `generateObject()` for structured workout data (returns typed JSON via Zod schema)
- Use `streamText()` only when streaming UX is needed (chat-like features)

## Prompt Architecture
- Store prompt templates in `src/lib/ai/prompts/` as template functions
- Each prompt function takes typed params and returns a string
- System prompt defines AI persona (certified personal trainer, sports scientist)
- User prompt provides specific context (goals, experience, equipment, history)

```ts
// Pattern for prompt templates
export function buildWorkoutPrompt(params: WorkoutPromptParams): string {
  return `Generate a ${params.duration}-week workout plan for...`;
}
```

## Structured Output
- Always use Zod schemas to validate AI output via `generateObject()`
- Define output schemas in `src/lib/validators/ai-output.ts`
- Never trust raw AI text — always parse into typed structures
- Handle validation failures gracefully (retry once, then show error)

## Rate Limiting & Costs
- Implement per-user rate limiting for AI generation (use Upstash Redis or in-memory)
- Track token usage per user for billing/quotas
- Free tier: limited generations/month. Pro tier: higher limits
- Use `gpt-4o-mini` for simple tasks, `gpt-4o` for complex plan generation

## Workout Generation Flow
1. User fills form: goals, experience level, available equipment, days/week, session duration
2. Server Action validates input with Zod
3. Build prompt from template + user context + past workout history
4. Call `generateObject()` with workout plan Zod schema
5. Validate response, save to database
6. Redirect user to new workout plan page

## Error Handling
- Wrap all AI calls in try/catch
- Timeout after 30 seconds (AI can be slow)
- Show skeleton UI while generating
- On failure: show user-friendly message, log full error server-side
- Never expose raw AI errors or prompt content to users
