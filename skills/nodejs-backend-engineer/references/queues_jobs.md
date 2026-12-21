# Queues & Background Jobs (BullMQ)

## Queue setup

```typescript
import { Queue, Worker, Job } from "bullmq";
import { redis } from "./shared/redis";

const emailQueue = new Queue("emails", { connection: redis });

// Producer (from service)
async function queueWelcomeEmail(userId: string, email: string) {
  await emailQueue.add(
    "welcome",
    { userId, email },
    { attempts: 3, backoff: { type: "exponential", delay: 2000 } },
  );
}
```

## Worker

```typescript
const emailWorker = new Worker(
  "emails",
  async (job: Job) => {
    switch (job.name) {
      case "welcome":
        await sendWelcomeEmail(job.data.email);
        break;
      default:
        throw new Error(`Unknown job: ${job.name}`);
    }
  },
  { connection: redis, concurrency: 5 },
);

emailWorker.on("failed", (job, err) => {
  console.error(`Job ${job?.id} failed:`, err.message);
});
```

## Patterns

- **Fire-and-forget**: add to queue, don't await the result.
- **Delayed jobs**: `{ delay: 60_000 }` — send 1 minute after creation.
- **Repeating jobs**: `{ repeat: { cron: "0 9 * * 1" } }` — every Monday at 9am.
- **Dead-letter queue**: jobs that exhaust retries — monitor and alert, don't silently drop.
- **Idempotency**: design job handlers to be safe to retry. Use `jobId` for deduplication.
