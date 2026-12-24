---
name: express-api
description: Builds and reviews Node.js HTTP APIs with Express or Hono. Covers project layout, routing, request validation with Zod, a single error handler and consistent error format, middleware order (body parsing, CORS, security headers, auth, logging), async error handling in Express 4 vs 5, and tests with supertest or Hono's app.request. Use when someone asks to build a REST API in Node, add an endpoint, review Express or Hono code, fix error handling or validation, or write API tests.
---

# Express and Hono HTTP APIs

Writes and reviews Node.js APIs that validate input, fail in a predictable way, and are covered by tests.

## When to use / When not to use

- Use for: new Express or Hono services, adding routes, code review of handlers and middleware, test setup.
- Not for: GraphQL servers, full-stack framework route handlers (Next.js, Remix) beyond plain Hono or Express, or other frameworks such as Fastify or NestJS.

## Before you start

- Check `package.json` for the framework and version. Express 5 and Express 4 differ in async error handling and route path syntax. Hono runs on Node, Bun, Deno and edge runtimes; ask which.
- Check TypeScript or JavaScript, ESM or CommonJS, and the test runner (Vitest, Jest, node:test).
- Ask for the auth method and the error format clients already expect.

## Workflow

1. **Layout.** Split the app from the server so tests can import the app without opening a port:
   `src/app.ts` (build and export app), `src/server.ts` (listen), `src/routes/*`, `src/middleware/*`.
2. **Middleware order (Express).**
   ```ts
   const app = express();
   app.use(helmet());
   app.use(cors({ origin: allowedOrigins }));
   app.use(express.json({ limit: "100kb" }));
   app.use(requestLogger);
   app.use("/v1/orders", auth, ordersRouter);
   app.use(notFound);
   app.use(errorHandler); // last, with 4 arguments
   ```
3. **Validate every input** (body, params, query) at the edge with a schema, then use only the parsed value:
   ```ts
   const CreateOrder = z.object({ sku: z.string().min(1), qty: z.number().int().positive() });
   router.post("/", async (req, res) => {
     const body = CreateOrder.parse(req.body); // ZodError goes to errorHandler
     const order = await orders.create(body);
     res.status(201).json(order);
   });
   ```
4. **Async errors.** Express 5 passes rejected promises from handlers to the error handler. Express 4 does not; wrap handlers (`(fn) => (req, res, next) => fn(req, res, next).catch(next)`) or every unhandled rejection hangs the request.
5. **One error handler, one format.**
   ```ts
   export function errorHandler(err, req, res, next) {
     if (err instanceof z.ZodError)
       return res.status(400).json({ error: { code: "invalid_request", details: err.issues } });
     if (err instanceof HttpError)
       return res.status(err.status).json({ error: { code: err.code, message: err.message } });
     req.log?.error(err);
     res.status(500).json({ error: { code: "internal", message: "Internal error" } });
   }
   ```
   Never send stack traces or database errors to clients.
6. **Hono equivalent.**
   ```ts
   import { Hono } from "hono";
   import { HTTPException } from "hono/http-exception";
   import { zValidator } from "@hono/zod-validator";

   const app = new Hono();
   app.post("/v1/orders", zValidator("json", CreateOrder), async (c) => {
     const body = c.req.valid("json");
     return c.json(await orders.create(body), 201);
   });
   app.onError((err, c) => {
     if (err instanceof HTTPException) return err.getResponse();
     console.error(err);
     return c.json({ error: { code: "internal" } }, 500);
   });
   export default app;
   ```
   Hono also ships middleware such as `hono/cors` and `hono/secure-headers`; check the Hono docs for the current list.
7. **Status codes.** 200 read, 201 created (with the resource), 204 no body, 400 invalid input, 401 not signed in, 403 not allowed, 404 missing, 409 conflict, 422 if the team uses it for semantic errors, 429 rate limited, 500 unexpected.
8. **Tests.** Test through HTTP, not by calling handlers:
   ```ts
   // Express
   import request from "supertest";
   const res = await request(app).post("/v1/orders").send({ sku: "A", qty: 0 });
   expect(res.status).toBe(400);
   // Hono
   const r = await app.request("/v1/orders", { method: "POST", body: JSON.stringify({ sku: "A", qty: 1 }), headers: { "Content-Type": "application/json" } });
   expect(r.status).toBe(201);
   ```
   Cover: happy path, each validation failure, auth missing and wrong, not found, and the error format.

## Review checklist

- Every route validates its inputs; no `req.body.x` used unchecked.
- Auth runs before the handler; authorization checks the resource owner, not just login.
- Body size limits set; CORS not `*` with credentials.
- No secrets or personal data in logs.
- Database queries parameterized.
- Errors reach one handler; no handler can hang without responding.
- Graceful shutdown closes the server and database pool on SIGTERM.

## Checks / Common mistakes

- Error handler registered before routes, or with three arguments (Express then treats it as normal middleware).
- Mixing Express 4 path patterns into Express 5 (wildcards and optional parameters changed); check the Express 5 migration guide.
- Calling `res.json` twice, or after `next(err)`.
- Trusting `X-Forwarded-For` without setting `trust proxy` correctly.

## Output

- The code changes, organized by file.
- Tests for the new or changed routes, and the command to run them.
- For reviews: findings ordered by severity, each with the file, the problem and the fix.
