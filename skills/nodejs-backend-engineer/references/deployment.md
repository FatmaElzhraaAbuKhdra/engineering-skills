# Deployment Reference (Node.js)

## Dockerfile (production-ready)

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

## Health check endpoint

```typescript
app.get("/health", async (_req, res) => {
  try {
    await db.$queryRaw`SELECT 1`;
    res.json({ status: "ok", uptime: process.uptime() });
  } catch {
    res.status(503).json({ status: "degraded", reason: "db unreachable" });
  }
});
```

## PM2 (without Docker)

```json
// ecosystem.config.json
{
  "apps": [{
    "name": "api",
    "script": "dist/server.js",
    "instances": "max",
    "exec_mode": "cluster",
    "env_production": { "NODE_ENV": "production" }
  }]
}
```

## Checklist before going live

- [ ] All secrets in environment variables, never in code
- [ ] `NODE_ENV=production`
- [ ] Logging to stdout (let the host collect it), not to files
- [ ] Health check endpoint responds correctly
- [ ] Graceful shutdown handles SIGTERM
- [ ] Rate limiting enabled
- [ ] DB migrations run before app starts
- [ ] Rollback plan: previous Docker image tag or PM2 `pm2 reload` with `--update-env`
