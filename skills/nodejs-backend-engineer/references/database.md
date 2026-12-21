# Database Patterns (Node.js)

## Prisma setup

```typescript
// src/shared/db.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query"] : ["error"],
  });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = db;
```

## Transaction pattern

```typescript
async function transferCredits(fromId: string, toId: string, amount: number) {
  return db.$transaction(async (tx) => {
    const sender = await tx.user.findUnique({ where: { id: fromId } });
    if (!sender || sender.credits < amount) {
      throw new AppError(400, "Insufficient credits");
    }

    await tx.user.update({ where: { id: fromId }, data: { credits: { decrement: amount } } });
    await tx.user.update({ where: { id: toId }, data: { credits: { increment: amount } } });

    return tx.transaction.create({ data: { fromId, toId, amount } });
  });
}
```

## Redis patterns

```typescript
import { createClient } from "redis";

const redis = createClient({ url: config.REDIS_URL });
await redis.connect();

// Cache-aside
async function getCachedUser(id: string): Promise<User> {
  const cached = await redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached) as User;

  const user = await db.user.findUniqueOrThrow({ where: { id } });
  await redis.setEx(`user:${id}`, 300, JSON.stringify(user)); // TTL 5 min
  return user;
}

// Rate limit token
async function checkRateLimit(key: string, limit: number, windowSec: number): Promise<boolean> {
  const count = await redis.incr(key);
  if (count === 1) await redis.expire(key, windowSec);
  return count <= limit;
}
```

## Migration discipline

- Never edit a migration file after it has been committed.
- Additive changes first (add nullable column), then fill data, then add NOT NULL constraint — in separate migrations.
- Always test `migrate down` before merging.
