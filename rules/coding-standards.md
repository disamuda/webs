# Coding Standards

## TypeScript
- Strict mode enabled (`"strict": true` in tsconfig)
- Never use `any` — use `unknown` and narrow with type guards
- Never use `as` type assertions unless absolutely necessary (add `// REASON:` comment)
- Prefer `interface` for object shapes, `type` for unions/intersections
- Use `const` by default, `let` only when reassignment is needed, never `var`
- All functions must have explicit return types (except inline callbacks)
- Use `readonly` for arrays/objects that shouldn't be mutated

## Naming Conventions
- **Files:** `kebab-case.ts` for utilities, `PascalCase.tsx` for components
- **Variables/functions:** `camelCase`
- **Types/Interfaces:** `PascalCase` (no `I` prefix)
- **Constants:** `UPPER_SNAKE_CASE` for true constants, `camelCase` for config objects
- **Booleans:** prefix with `is`, `has`, `can`, `should` (e.g., `isLoading`, `hasAccess`)
- **Event handlers:** prefix with `handle` in component, `on` in props (e.g., `handleClick`, `onClick`)
- **Server Actions:** prefix with action verb (e.g., `createWorkout`, `updateProfile`)

## File Organization
- One component per file (except small, tightly-coupled helpers)
- Co-locate related files: component + its hooks + its types in same directory
- Max file length ~300 lines — split if larger
- Import order: 1) React/Next 2) External libs 3) Internal `@/` imports 4) Relative imports — blank line between groups

## Functions
- Keep functions small (< 30 lines preferred)
- Max 3 parameters — use an options object for more
- Pure functions preferred — minimize side effects
- Early returns over nested conditionals

## Error Handling
- Use try/catch at the boundary (API route, Server Action, event handler)
- Define typed error responses: `{ success: true, data: T } | { success: false, error: string }`
- Never `console.log` in production code — use structured logger or remove
- User-facing errors must be human-readable, never raw exception messages

## Comments
- Don't comment obvious code — prefer self-documenting names
- DO comment: business logic rationale, non-obvious workarounds, "why" not "what"
- Use JSDoc for public utility functions and shared types
- TODO format: `// TODO(feature): description`

## Exports
- Named exports only — no default exports (except Next.js pages which require it)
- Re-export from `index.ts` barrel files at directory level
- Keep barrel files thin — only re-exports, no logic
