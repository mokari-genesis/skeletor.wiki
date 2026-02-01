# Frontend Conventions

## Stack
- Vite + React + TypeScript
- React Router
- TanStack Query
- React Hook Form + Zod
- shadcn/ui + Tailwind
- Vitest + Testing Library

Avoid “utils.ts dumping grounds”.

---

## State Management
- Server state → TanStack Query
- UI state → React state/hooks
- Avoid global state unless clearly justified

---

## Forms
- React Hook Form + Zod only
- Always validate input
- Disable submit while loading
- Show clear validation errors

---

## UI Rules
- Use shadcn components by default
- Prefer composition over prop drilling
- Avoid custom CSS unless necessary

---

## Testing
Add tests for:
- Route protection
- Critical user flows
- Complex logic

Avoid snapshot tests except for simple stable components.
