# Styling Reference (React)

## Tailwind — the right way

```tsx
// Wrong: everything inline, unreadable
<div className="flex flex-col items-center justify-between p-4 bg-white rounded-lg shadow-md hover:shadow-lg transition-shadow duration-200 cursor-pointer border border-gray-200 hover:border-blue-500">

// Right: extract to a component with named variants
function Card({ children, interactive = false }: CardProps) {
  return (
    <div className={cn(
      "flex flex-col p-4 bg-white rounded-lg shadow-md border border-gray-200",
      interactive && "cursor-pointer hover:shadow-lg hover:border-blue-500 transition-shadow",
    )}>
      {children}
    </div>
  );
}
```

Use `clsx` or `cn` (clsx + tailwind-merge) to conditionally join class names.

## CSS Modules

```tsx
// UserCard.module.css
.card { ... }
.card--highlighted { ... }
.title { ... }

// UserCard.tsx
import styles from "./UserCard.module.css";

function UserCard({ highlighted }: { highlighted?: boolean }) {
  return (
    <div className={`${styles.card} ${highlighted ? styles["card--highlighted"] : ""}`}>
      <h3 className={styles.title}>...</h3>
    </div>
  );
}
```

## Design tokens / theming

```css
/* globals.css */
:root {
  --color-primary: #3b82f6;
  --color-text: #111827;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --radius-md: 0.5rem;
}
[data-theme="dark"] {
  --color-text: #f9fafb;
}
```

## Responsive design

- Mobile-first: base styles = mobile, `md:` / `lg:` = wider.
- Never hardcode pixel breakpoints in JS — use CSS media queries.
- Use `min-width` (progressive enhancement) over `max-width`.
