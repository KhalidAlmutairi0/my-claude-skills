---
name: debug-api-route
description: Diagnose a failing Next.js API route — read logs, reproduce, isolate the failure, and propose a fix. Use when the user says /debug-api-route, "this route is broken", "API returns 500", or names a specific app/api/* path that's failing.
---

# Debug API Route

Structured triage for Next.js App Router API routes (`app/api/*/route.ts`).

## When to invoke

User says any of: `/debug-api-route`, "the X route is broken", "API returns 500", "/api/foo is failing", or pastes a 4xx/5xx response.

## Inputs

Ask only if not stated:
1. Route path (e.g. `/api/generate`).
2. Request that triggers it (method, body, headers if non-obvious).
3. Observed vs expected behavior.
4. Whether it fails locally, in production, or both.

## Triage — in order

### 1. Read the route source
- Open `app/api/<route>/route.ts`.
- Note: HTTP methods handled, request parsing, external calls (Supabase, pptx-service, LLM APIs), error handling.

### 2. Reproduce
- If local: start the dev server, hit the endpoint with `curl` using the exact failing request.
- Capture: status code, response body, full server log lines for the request.
- If only prod fails, ask for production logs (Vercel, CloudWatch, etc.) — don't guess.

### 3. Isolate the layer
Walk down the stack and find the first thing that breaks:
- Request parsing (JSON shape, missing fields, content-type)?
- Auth / session?
- Validation (Zod, manual checks)?
- Database query (Supabase RLS, missing row, type mismatch)?
- External service (pptx-service, LLM, file storage)?
- Response serialization (Date objects, undefined, circular refs)?

Name the **specific line** where the failure originates.

### 4. Common Next.js App Router traps — check these
- Route returns `undefined` instead of `Response` / `NextResponse`.
- Reading `request.body` more than once.
- Tempdir cleaned up before file is read into memory (see commit fd9494c).
- Missing `export const dynamic = 'force-dynamic'` for routes that should not be cached.
- Server-only code (`fs`, secrets) accidentally imported by a client component.
- Edge runtime route using Node-only APIs.

### 5. Propose the fix
Format:
```
Root cause: <one sentence — the actual mechanism>

Evidence:
- <log line / code path / repro output that proves it>

Fix:
<concrete code change with file:line>

Verification:
- <how to confirm the fix works after applying>
```

If unsure between two causes, state both and what test would distinguish them.

## Rules

- Reproduce before proposing a fix. No fixes from vibes.
- Don't add try/catch as a "fix" — that hides the bug. Only catch where you have a real recovery path.
- Don't refactor surrounding code while debugging. One bug, one fix.
- If the root cause is upstream (Supabase schema, missing env var, pptx-service down), say so — don't patch the route to mask it.
