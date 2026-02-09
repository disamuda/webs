# UI Patterns

## shadcn/ui
- Use shadcn/ui as the primary component library (installed in `src/components/ui/`)
- Customize via CSS variables in `globals.css` — don't modify shadcn source files
- Compose complex UI from shadcn primitives (Dialog, Card, Table, Form, etc.)
- Use `cn()` utility from `src/lib/utils.ts` for conditional class merging

## Tailwind CSS
- Mobile-first: write base styles for mobile, use `sm:`, `md:`, `lg:` for larger screens
- Use design tokens from `tailwind.config.ts` — avoid arbitrary values like `w-[347px]`
- Spacing: stick to the scale (4, 6, 8, 12, 16, 24) — keep consistent
- Max width for content areas: `max-w-7xl mx-auto` for main content
- Dark mode: use `dark:` variant — support both themes from day one

## Component Patterns
- Props interface defined above component: `interface WorkoutCardProps { ... }`
- Destructure props in function signature
- Use `forwardRef` when wrapping native elements or shadcn components
- Composition over configuration — prefer children/slots over many boolean props

```tsx
// Good: composable
<Card>
  <CardHeader><CardTitle>Push Day</CardTitle></CardHeader>
  <CardContent>{children}</CardContent>
</Card>

// Bad: over-configured
<WorkoutCard title="Push Day" showBadge={true} variant="highlighted" size="lg" />
```

## Forms
- Use `react-hook-form` + `zod` resolver for all forms
- Shared Zod schemas between form validation and server-side validation
- Show inline field errors below inputs
- Disable submit button while submitting, show loading spinner
- Use Server Actions as form action for progressive enhancement

## Loading & Empty States
- Every async page must have a `loading.tsx` with skeleton placeholders
- Empty states: helpful message + CTA (e.g., "No workouts yet — Generate your first plan")
- Error states: clear message + retry button
- Use `react-hot-toast` or shadcn `Sonner` for success/error toasts after actions

## Accessibility
- All interactive elements must be keyboard accessible
- Use semantic HTML: `<main>`, `<nav>`, `<section>`, `<article>`
- Images need `alt` text, decorative images get `alt=""`
- Form labels linked to inputs (shadcn Form handles this)
- Color contrast: meet WCAG AA minimum (4.5:1 for text)

## Charts & Data Visualization
- Use `recharts` for progress charts (weight lifted, volume, frequency)
- Wrap chart components in `"use client"` — they require browser APIs
- Provide meaningful axes labels and tooltips
- Support responsive sizing with container queries or `ResponsiveContainer`
