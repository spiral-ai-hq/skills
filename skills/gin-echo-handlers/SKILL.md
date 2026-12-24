---
name: gin-echo-handlers
description: Writes and reviews Go HTTP handlers for Gin and Echo the way each framework intends - binding and validation, one central error handler with a JSON problem body, safe context use in goroutines, fixed middleware order and httptest tests against the real router. Use when the user asks to "add a Gin endpoint", "write an Echo handler", "review our Gin/Echo API" or "fix error handling in our Go HTTP handlers".
---

# Gin and Echo handlers

Use this for HTTP handler code in a Go service built on Gin or Echo.

## 1. Detect the framework and version

Read `go.mod`:

- `github.com/gin-gonic/gin vX.Y.Z` → Gin (handler signature `func(c *gin.Context)`).
- `github.com/labstack/echo/v4` → Echo v4 (handler signature `func(c echo.Context) error`).
- Both or neither: ask which one the new code belongs to. Never mix frameworks in one service.

Read the router setup (`gin.New()` / `gin.Default()` / `echo.New()`), existing middleware, the error type the service uses and two existing handlers. Match their structure.

## 2. Input binding and validation

**Gin** (validation via `go-playground/validator` struct tags `binding:"required,email"`):
```go
var req CreateUserRequest
if err := c.ShouldBindJSON(&req); err != nil {
    _ = c.Error(apperr.BadRequest(err))  // handled by error middleware
    c.Abort()
    return
}
```
Use `ShouldBind*` (returns the error), not `Bind*` (writes a 400 itself and blocks custom error bodies). Use `ShouldBindUri` / `ShouldBindQuery` for path and query structs.

**Echo** (`c.Bind` does not validate; register a validator):
```go
type CustomValidator struct{ v *validator.Validate }
func (cv *CustomValidator) Validate(i any) error { return cv.v.Struct(i) }
e.Validator = &CustomValidator{v: validator.New()}

func (h *Handler) Create(c echo.Context) error {
    var req CreateUserRequest
    if err := c.Bind(&req); err != nil {
        return echo.NewHTTPError(http.StatusBadRequest, "invalid body")
    }
    if err := c.Validate(&req); err != nil {
        return apperr.BadRequest(err)
    }
    ...
}
```
Validation tags in Echo use `validate:"required"`. Binding and validation errors return **400** (or 422 if the API already uses it).

## 3. Central error handling

One place maps domain errors to status codes and a JSON body. Use RFC 9457 (Problem Details for HTTP APIs) shape unless the API already has its own:

```json
{"type": "about:blank", "title": "Not Found", "status": 404, "detail": "user 42 not found"}
```
with `Content-Type: application/problem+json`.

- **Gin**: a middleware that calls `c.Next()` then inspects `c.Errors.Last()`, maps with `errors.As`/`errors.Is`, and writes the body once. Handlers call `c.Error(err)` and return.
- **Echo**: set `e.HTTPErrorHandler = func(err error, c echo.Context) {...}`; handlers `return err`. Check `c.Response().Committed` before writing.
- Unknown errors → 500 with a generic message; log the real error with the request ID. Never return internal error text, SQL or stack traces to clients.

## 4. Context and goroutines

- Never use `*gin.Context` or `echo.Context` in a goroutine that can outlive the handler: both are pooled and reused for the next request.
- Pass `c.Request.Context()` (Gin) or `c.Request().Context()` (Echo) to downstream calls (DB, HTTP clients) so cancellation propagates.
- For work that must continue after the response, use `context.WithoutCancel(ctx)` (Go 1.21+) or a fresh context with timeout, and copy needed values out first. In Gin, `c.Copy()` is the documented way to hand a read-only copy to a goroutine.

## 5. Middleware order

Register in this order, before routes:

1. Recovery (`gin.Recovery()` / `middleware.Recover()`)
2. Request ID (`requestid` / `middleware.RequestID()`)
3. Logging (with the request ID)
4. CORS / security headers if used
5. Auth (per group where only some routes need it)
6. Routes

Prefer `gin.New()` with explicit middleware over `gin.Default()` so the order is visible. Set `gin.SetMode(gin.ReleaseMode)` in production. Set server timeouts on the `http.Server` (`ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`) instead of `r.Run()` / `e.Start()` defaults.

## 6. Tests

Test handlers through the real router with `net/http/httptest`, so middleware and error mapping are covered:

```go
r := NewRouter(deps)  // the same function main uses
w := httptest.NewRecorder()
req := httptest.NewRequest(http.MethodPost, "/users", strings.NewReader(`{"email":"x"}`))
req.Header.Set("Content-Type", "application/json")
r.ServeHTTP(w, req)  // Echo: e.ServeHTTP(w, req)
if w.Code != http.StatusBadRequest { t.Fatalf("status = %d, want 400", w.Code) }
```

Per endpoint, cover at least: success, bad input (400), auth failure (401/403), and a not-found or domain error. Run `go test -race ./...`.

## Review checklist

| Check | Bad sign |
|---|---|
| Binding | `c.BindJSON` in Gin with custom error body; Echo `c.Bind` without `Validate` |
| Errors | `c.JSON(500, err.Error())` scattered in handlers |
| Context | `go func() { ... c.JSON ... }()`, `c` captured in a goroutine |
| Middleware | auth before recovery; logging without request ID |
| Tests | handler called directly with a hand-built context only |

## Output

```
Framework: Gin v1.x / Echo v4.x
| Endpoint | Binding | Errors mapped | Context safe | Tests (ok/bad/auth) |
|---|---|---|---|---|
Findings: <file:line — problem — fix>
go test -race ./...: <result>
```
