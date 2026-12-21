# Express / Fastify Patterns

## Express app bootstrap

```typescript
import express from "express";
import helmet from "helmet";
import cors from "cors";
import { rateLimit } from "express-rate-limit";
import { errorHandler } from "./shared/errors";
import { usersRouter } from "./features/users/users.router";

export function createApp() {
  const app = express();

  app.use(helmet());
  app.use(cors({ origin: process.env.ALLOWED_ORIGINS?.split(",") }));
  app.use(express.json({ limit: "1mb" }));
  app.use(rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));

  app.get("/health", (_req, res) => res.json({ status: "ok" }));
  app.use("/api/users", usersRouter);

  app.use(errorHandler);
  return app;
}
```

## Graceful shutdown

```typescript
const server = app.listen(PORT, () => console.log(`Listening on ${PORT}`));

process.on("SIGTERM", () => {
  server.close(async () => {
    await db.end();
    process.exit(0);
  });
});
```

## Config validation on startup

```typescript
import { z } from "zod";

const EnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  PORT: z.coerce.number().default(3000),
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
});

export const config = EnvSchema.parse(process.env);
```
