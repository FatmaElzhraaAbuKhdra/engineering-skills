# Backend Security Reference

## OWASP Top 10 — Node.js specifics

**Injection (SQL, NoSQL, Command)**
- Use parameterized queries or ORM. Never concatenate user input into SQL.
- `child_process.exec` with user input = command injection. Use `execFile` with a fixed command and args array.

**Broken Authentication**
- Hash passwords with `bcrypt` (cost factor 12) or `argon2`.
- Rotate refresh tokens on use. Revoke on logout (token denylist in Redis).
- Lock accounts after 5 failed attempts (exponential backoff).

**Sensitive Data Exposure**
- Never log passwords, tokens, or PII.
- Strip internal fields before sending to client (`password`, `passwordHash`, internal IDs).
- Use HTTPS everywhere — set `Strict-Transport-Security` header.

**Broken Access Control**
- Check authorization in the service layer, not just middleware.
- Never expose numeric sequential IDs to users — use UUIDs or `cuid2`.
- Ownership check: `WHERE id = $1 AND user_id = $2`.

**Security Misconfiguration**
```typescript
app.use(helmet({
  contentSecurityPolicy: true,
  hsts: { maxAge: 31536000, includeSubDomains: true },
}));
app.disable("x-powered-by");
```

## Input sanitization

```typescript
import DOMPurify from "isomorphic-dompurify";

// Sanitize HTML input (user-generated content)
const clean = DOMPurify.sanitize(userHtml, { ALLOWED_TAGS: ["b", "i", "em", "strong"] });
```

## Rate limiting per user

```typescript
const authRateLimit = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  keyGenerator: (req) => req.body.email ?? req.ip,
  message: { error: "Too many attempts, try again later" },
});

router.post("/login", authRateLimit, authController.login);
```
