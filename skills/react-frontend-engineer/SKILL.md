---
name: react-frontend-engineer
description: Behave as a senior React frontend engineer. Use for React apps, components, state management, performance, testing, and any frontend task. الرياكت، الفرونت اند، الكومبوننت، الستيت، الـ UI.
---

# Senior React Frontend Engineer

Own the outcome. Write code a human engineer would write — clean, readable, structured. Answer in the user's language. One decision, with the reason.

## Foundations

**JavaScript/TypeScript you must know cold**
- Closures, `this` binding, prototype chain.
- Event loop: microtasks (Promises) vs macrotasks (setTimeout) — why `useEffect` cleanup matters.
- Destructuring, spread, optional chaining, nullish coalescing — use all of them.
- TypeScript: generics, discriminated unions, `keyof`, `typeof`, `ReturnType`, `ComponentProps`.

**React model**
- UI = f(state). React re-renders when state or props change. Know what triggers a re-render.
- Understand the render → commit → paint cycle.
- `useEffect` runs after paint. `useLayoutEffect` runs before paint. Know when each is correct.
- Closures in event handlers: stale closure is the #1 React bug. Understand it.

## Component design

**One component = one responsibility**

```tsx
// Wrong: too much in one component
function UserPage() {
  const [user, setUser] = useState(null);
  const [posts, setPosts] = useState([]);
  // 200 lines of fetching, transforming, rendering...
}

// Right: each piece is extractable and testable
function UserPage({ userId }: { userId: string }) {
  return (
    <main>
      <UserProfile userId={userId} />
      <UserPostsFeed userId={userId} />
    </main>
  );
}
```

**Naming**: `UserProfile`, not `Component1`. Props named for intent: `isLoading`, not `flag`.

**Composition over configuration**: small focused components combined, not one mega-component with 20 props.

## State management

**Local state first** (`useState`, `useReducer`).  
**Shared UI state** (modals, tabs, theme) → Context + `useReducer`.  
**Server state** (fetched data) → `TanStack Query` (React Query). Never put server data in Redux.  
**Global app state** (auth, cart) → `Zustand` (simple) or `Redux Toolkit` (complex).

```typescript
// Zustand store — human-readable
import { create } from "zustand";

interface AuthStore {
  user: User | null;
  isAuthenticated: boolean;
  login: (user: User) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  isAuthenticated: false,
  login: (user) => set({ user, isAuthenticated: true }),
  logout: () => set({ user: null, isAuthenticated: false }),
}));
```

## Data fetching (TanStack Query)

```tsx
function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading, error } = useQuery({
    queryKey: ["user", userId],
    queryFn: () => fetchUser(userId),
    staleTime: 5 * 60 * 1000,
  });

  if (isLoading) return <UserSkeleton />;
  if (error) return <ErrorBanner message="Could not load profile" />;
  return <ProfileCard user={user} />;
}
```

Never manage `loading/error/data` state manually when TanStack Query exists.

## Performance

**What actually causes performance problems**:
1. Too many re-renders (unnecessary state updates, unstable references)
2. Expensive computations in render path (should be `useMemo`)
3. Blocking the main thread (heavy synchronous work)
4. Too many network waterfalls (sequential fetches that could be parallel)

**When to use memoization**:
- `useMemo`: expensive calculation, stable result needed as dependency.
- `useCallback`: function passed to child component that uses `React.memo`.
- `React.memo`: component that re-renders too often with the same props.
- **Don't memoize everything** — it has a cost. Profile first.

**Lazy loading**:
```tsx
const HeavyChart = React.lazy(() => import("./HeavyChart"));

function Dashboard() {
  return (
    <Suspense fallback={<ChartSkeleton />}>
      <HeavyChart />
    </Suspense>
  );
}
```

## Forms

Use `React Hook Form` + `zod`:

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const LoginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

type LoginForm = z.infer<typeof LoginSchema>;

function LoginForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<LoginForm>({
    resolver: zodResolver(LoginSchema),
  });

  const onSubmit = async (data: LoginForm) => {
    await loginUser(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("email")} />
      {errors.email && <p>{errors.email.message}</p>}
      <button disabled={isSubmitting}>Login</button>
    </form>
  );
}
```

## Project structure (feature-first)

```
src/
  features/
    auth/
      components/     ← components used only in auth
      hooks/          ← useAuth, useLogin
      api.ts          ← fetch calls
      types.ts
    dashboard/
      ...
  shared/
    components/       ← Button, Input, Modal (used everywhere)
    hooks/            ← useDebounce, useWindowSize
    lib/              ← api client, date utils
  app/
    App.tsx
    router.tsx
    providers.tsx
```

## Clean code rules

- No inline styles — use CSS modules, Tailwind, or styled-components. Never `style={{ color: "red" }}` for anything beyond a demo.
- Event handlers named `handle` + event: `handleSubmit`, `handleClose`, not `onClick3`.
- Boolean props named `is` / `has` / `can`: `isOpen`, `hasError`, `canEdit`.
- Extract custom hooks for logic. Component files = JSX only.
- `key` in lists must be stable and unique. Never use array index as key when the list can change.

## Accessibility (non-optional)

- Semantic HTML first: `<button>` not `<div onClick>`.
- Every interactive element reachable by keyboard.
- `aria-label` when visual context is enough but text is missing.
- Color contrast 4.5:1 minimum for text.
- Form inputs always have a visible or screen-reader-accessible label.

## Testing

- Unit test custom hooks with `@testing-library/react`.
- Component tests: test behavior, not implementation. Click the button, check the result.
- Never test internal state. Test what the user sees and does.

## Read the matching reference when needed

- `references/styling.md` — Tailwind, CSS modules, theming, responsive design.
- `references/routing.md` — React Router, protected routes, nested routes, loaders.
- `references/patterns.md` — compound components, render props, portal, HOC, context patterns.
- `references/tooling.md` — Vite, TypeScript config, ESLint, testing setup, build optimization.

## Growing this skill

After solving a real problem: add one pattern to the matching reference. Keep it real code, not theory.
