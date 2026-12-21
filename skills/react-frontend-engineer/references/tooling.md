# Frontend Tooling Reference

## Vite project setup (React + TypeScript)

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app && npm install
```

**Key dependencies to add**:
```bash
npm install @tanstack/react-query zustand react-hook-form @hookform/resolvers zod
npm install react-router-dom
npm install -D @testing-library/react @testing-library/jest-dom @testing-library/user-event vitest jsdom
```

## TypeScript config (strict mode)

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  }
}
```

## ESLint config (flat, ESLint 9)

```js
// eslint.config.js
import reactPlugin from "eslint-plugin-react";
import hooksPlugin from "eslint-plugin-react-hooks";
import tsPlugin from "@typescript-eslint/eslint-plugin";

export default [
  { plugins: { react: reactPlugin, "react-hooks": hooksPlugin, "@typescript-eslint": tsPlugin } },
  { rules: {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn",
    "@typescript-eslint/no-explicit-any": "error",
  }},
];
```

## Vitest setup

```typescript
// vite.config.ts
export default defineConfig({
  test: {
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    globals: true,
  },
});

// src/test/setup.ts
import "@testing-library/jest-dom";
```

## Build optimization

- Analyze bundle: `npx vite-bundle-visualizer`
- Lazy-load heavy routes with `React.lazy`
- Externalize large libs in Vite if hosting them on CDN
- Image optimization: use `<picture>` with WebP + fallback, or a CDN that transforms images
