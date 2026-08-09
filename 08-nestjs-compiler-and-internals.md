# 08 — Compile Pipeline, Runtime Internals & The Production Checklist

The last chapter before you ship. Two things separate "an app that runs" from
"an app that survives production": **understanding exactly what your code turns
into** (the compiler layer) and **understanding what Nest does at runtime** (the
internals). Then a checklist that covers everything you'd otherwise learn in your
first on-call.

---

## PART I — The Compiler: how your TS becomes a running process

### 1.1 The default pipeline (tsc, CommonJS)

```
src/**/*.ts ──tsc──▶ dist/**/*.js + dist/**/*.d.ts + : =>nest build ──▶ node dist/main.js
```

- `nest build` = `tsc -p tsconfig.build.json` (extends `tsconfig.json`, excludes
  `test/`, `node_modules`, and `dist` itself). No bundler in the default path.
- Output is **CommonJS** in Nest 11 (`"module": "commonjs"`) — one file per input
  file; all decorators & metadata compiled into runtime code.
- `nest start --watch` = build + node + file watcher (dev loop only).
- The CLI's `nest-cli.json` configures the compiler (builder, sourceRoot, assets).

### 1.2 The SWC option — 10x faster compilation (official)

Nest supports SWC (Rust-based) as a *builder* with identical API surface:

```bash
# dev w/ SWC hot reload
nest start -b swc --watch
# or persist it:
# nest-cli.json → "compilerOptions": { "builder": "swc" }
```

**Critical trade-off — SWC does NOT type-check**. `emitDecoratorMetadata` is
supported, and plugins like `@nestjs/swc` handle decorators, but `strict` null
safety, unused vars — all the checks — are skipped. Production rule:

> Use SWC for **dev/watch only**; CI and deploy must run `tsc -p tsconfig.json
> --noEmit` (type-check) and `nest build` (output). `nest build -b swc` for prod
> artifact is a common performance shortcut — it's safe *only* if you type-check
> separately in CI.

### 1.3 tsconfig flags worth knowing (production grade)

```jsonc
// tsconfig.build.json (the build tsconfig) — typical prod settings
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "declaration": true,              // emits .d.ts — matters only for libraries
    "sourceMap": true,                // keep! enables --enable-source-maps at runtime
    "incremental": true,              // .tsbuildinfo cache — speeds CI rebuilds
    "outDir": "dist"
  },
  "exclude": ["node_modules", "test", "dist", "**/*.spec.ts", "**/*.e2e-spec.ts"]
}
```

Gotchas that WILL bite you:

| Gotcha | What happens | Fix |
| ------ | ------------ | --- |
| **Path aliases** (`@app/...` via `paths`) | Compile happily; **CJS runtime can't resolve** `@app/` → "Cannot find module" | Relative imports, or `tsconfig-paths/register` at entry |
| **Isolated modules** (forced under SWC) | `export type` required for type-only exports; const-export enums break | Follow the rule: `import { type X }` consistently |
| **Decorator metadata** (`experimentalDecorators: false`, next TS new-style decorators) | DI silently breaks at runtime — "cannot resolve dependencies" | Keep legacy flags exactly as `nest new` scaffold sets |
| **Default exports** mixed with named | Works in CJS, breaks under ESM-upgraded Nest | Follow scaffold: named exports (it rarely matters, but be consistent) |
| **Bundle/webpack builder** (`nest build --webpack`) | One fat file — caching & startup trade-offs; used for some monorepos | Default is fine for services |

### 1.4 Running the artifact (prod mode)

```bash
NODE_ENV=production node dist/main.js
# debugging stack traces:
NODE_OPTIONS="--enable-source-maps" node dist/main.js
# heap cap (tune per app; do NOT set arbitrarily low):
NODE_OPTIONS="--max-old-space-size=1536 --enable-source-maps" node dist/main.js
```

There is no tree-shaking for Node servers — and nothing to gain from it: bundle
size is irrelevant. What matters is keeping decorator metadata in sync: upgrade
core packages together (`nest update`, `npm-check-updates`) so `@nestjs/*`
versions and TypeScript stay compatible.

---

## Part II — Runtime internals (what Nest actually does at boot & per request)

### 2.1 Bootstrap

```
NestFactory.create(AppModule)
  1. Scans module tree (AppModule → imports) recursively
  2. Extracts providers/controllers/guards/pipes/filters from decorators metadata
  3. Builds the dependency graph — resolves constructor params of every provider
  4. Instantiates & caches singletons (lazy: only when first needed)
  5. Runs lifecycle hooks: onModuleInit → onApplicationBootstrap
  6. Attaches the HTTP adapter (Express) and starts listening
```

Failure at step 1–5 = **crash at boot, nothing listens** — why "config missing"
breaks at startup (good) and why a missing provider angular doesn't lurk until
first request.

### 2.2 DI semantics you'll debug

- Constructor params resolve by **type token** (`@Injectable()` class token is the
  class itself); string tokens via `@Inject('TOKEN')`.
- Static providers are **lazy** — instantiated when first requested; REQUEST-scoped
  per request; TRANSIENT per injection.
- The **dependency you get is the one registered in the module where the consumer
  is declared** (or imported+exported). "Nest can't resolve dependencies" =
  not registered / not exported / circular→ `forwardRef`.
- `providedIn`-style hoisting doesn't exist — Nest modules are explicit on purpose.

### 2.3 The adapter layer (platform switching)

- Default = Express. Body parsing via Express's `json`/`urlencoded`; `@Param`
  strings; raw Node server under the hood.
- **Fastify** (option): `NestFactory.create<NestFastifyApplication>(AppModule, new FastifyAdapter())` — faster JSON, schema-first routes; middleware ecosystem differs; you lose Express-only libs (some logging/compression middlewares) — those have Fastify ports. Choose at **scaffold time**; migrating later is a project.
- The `ExecutionContext` gives you `switchToHttp()/switchToWs()/switchToRpc()`
  — your interceptors/guards are platform-agnostic by this switch.

### 2.3b The observable heart

- Controller methods returning a **value** are internally treated as
  `of(value)` (RxJS); interceptors chain Rx operators around that observable.
  Streaming (SSE, file download) = return an Observable from an `@Sse()` handler.
- Errors "escaping" async handlers are translated to HTTP responses by the
  filters; an unhandled rejection Nest didn't observe still crashes the process
  → **global filter + `process.on('unhandledRejection')` handler at boot** (see 06).

### 3.4 Global bindings order matters

```ts
// app.module.ts
providers: [
  { provide: APP_GUARD, useClass: ApiKeyGuard },      // #1 runs first
  { provide: APP_GUARD, useClass: RolesGuard },      // #2 runs second
  { provide: APP_INTERCEPTOR, useClass: LoggingInterceptor },
  { provide: APP_FILTER, useClass: AllExceptionsFilter },
  { provide: APP_PIPE, useClass: ValidationPipe },
]
```

- Order = registration order within each kind; guards vs interceptors vs pipes
  still execute in the fixed pipeline order (03 diagram).
- Prefer `APP_*` over `app.useGlobal*` — module-scoped, testable.

### 3.5 Resource/connection lifecycle: graceful shutdown

```ts
app.enableShutdownHooks();            // SIGTERM/SIGINT → onModuleDestroy on all resources
```

Plus honest connection closing:

- DB pools/Prisma close in `onModuleDestroy` (already covered 04).
- Configure in-flight timeout: `server.requestTimeout`, `headersTimeout`
  (set on the Express server: `app.getHttpServer().requestTimeout = 30_000`),
  keepAlive: `server.keepAliveTimeout` default Node ≥18 is good.
- K8s: give SIGTERM → app drains up to `terminationGracePeriodSeconds` (default
  30s), then the orchestrator kills the rest — design 0-downtime deploys.

---

## PART III — Production Preflight Checklist (ship after this)

Each line = a required gate before production traffic. Adapted to Nest 11/Node 24.

### A. Build & artifact
- [ ] CI runs `tsc --noEmit` (type-check) separate from `nest build`
- [ ] `npm ci` (locked versions) for reproducible install; never `npm install` in CI
- [ ] Source-maps enabled; logs carry `--enable-source-maps` in prod start
- [ ] Version stamp injected (`APP_VERSION` env / `package.json` version) visible in `/health` + logs
- [ ] Artifact = `dist/` only (don't ship `src`); Docker copies only what's needed
- [ ] `nest build` (tsc) used for prod image; SWC only for dev/watch (or type-check in CI)

### B. Config & secrets
- [ ] `ConfigModule.forRoot({ isGlobal: true, validate })` — **fail fast** on missing vars with a custom `validate()` fn (throws boot error), or a Joi/Zod schema
- [ ] No secrets in source, code comments, or logs; `.env` gitignored; secret scanning in CI
- [ ] `NODE_ENV=production` set; prod ≠ dev paths (no debug endpoints, docs off)
- [ ] Separate `.env` per environment (CI → staging → prod)

### C. Runtime hardening & perf
- [ ] `helmet()` + `compression()` middleware on
- [ ] Body-size limit: `app.use(json({ limit: '1mb' }))` (or `urlencoded`) — reject absurd payloads early
- [ ] HTTP timeouts set: request/headers/keep-alive tuned (§3.5)
- [ ] DB pool size → your DB's max conns − headroom; statement_timeout on queries
- [ ] No sync-I/O or CPU loops in the request path (event loop); long tasks → BullMQ/worker threads
- [ ] `app.enableShutdownHooks()` + graceful drain; orchestration `terminationGracePeriodSeconds ≥ 30`

### D. Security
- [ ] Auth (05) enforced app-wide via `APP_GUARD` + `@Public()` for exceptions
- [ ] CORS allowlist = real origins only; never `*` in prod for credentialed endpoints
- [ ] Rate limiting (05 throttler) global + per-route, config-driven
- [ ] ValidationPipe global with `whitelist: true, forbidNonWhitelisted: true`
- [ ] Cookie auth (if any): `httpOnly, sameSite: 'strict', secure: true`; CSRF tokens for cookie-session UIs
- [ ] Errors: global filter — no stack/Paths internals in HTTP body; log detail only server-side
- [ ] `npm audit --production` in CI; Dependabot on; lockfile committed

### E. Data integrity
- [ ] `synchronize: false` in prod; migrations run as deployment step (before code roll)
- [ ] Backup schedule + **restore drill** (at least quarterly) — test not just the backup
- [ ] Transactions where money/atom-consistency is involved; row locks for seats
- [ ] Indexes for every hot query path (verify with `EXPLAIN ANALYZE` on staging data volume)
- [ ] PII aware: logs redact emails/tokens (`pino` redact paths)

### F. Observability & reliability
- [ ] JSON structured logs via `nestjs-pino` (see 06) — one line per request: reqId,
      latency, userId, route, status
- [ ] Liveness `/health` (process up) + Readiness `/health/ready` (DB/Redis check) —
      k8s/loadbalancer probes point at them (07)
- [ ] Metrics endpoint on separate port (Prometheus `/metrics`) — request rate, latency
      histogram, error rate, event-loop lag
- [ ] Error tracking (Sentry) with source-mapped stack traces
- [ ] Alerts on: 5xx rate > threshold, 99th % latency, pod restarts, DB connections maxed

### G. Deploy & rollback
- [ ] Zero-downtime strategy: rolling/RED enumold-new with health-gate (never
      "stop-all-then-start")
- [ ] Migrations applied **before** new code (additive first, then delete-phase migration)
- [ ] Cache invalidation/versioning after deploy (stale Redis keys — see 04 §7)
- [ ] Feature flags for risky paths; canary when possible (K8s `maxUnavailable: 0`)
- [ ] Smoke test in prod after deploy (health + one business route + one write+cleanup?)
- [ ] Drills: fail over PostgreSQL, Redis outage page, queue replay, DB restore
- [ ] `main.ts` minimizes world-blocking config; `NestFactory` static graph boot
      (no top-level side effects on import — top-level await in ESM blocks boot)

### G. People & process
- [ ] Runbook written and reachable: who restores the DB, how to replay queues, the alert responses
- [ ] Alerting paging realistic (no cricket noise)
- [ ] Reserved env permissions (prod secrets only in secret store, not shared drive)

---

### Real-world flow — the 30-minute preflight rehearsal

```
npm ci
npm run lint && npm run test
npm run build (tsc)
NODE_ENV=production node dist/main.js   # boots on staging
curl -f http://localhost:3000/health    # readiness passes: DB, Redis up
# migration applied, smoke route returns 200
# then promote: k8s rollout with health-gate
curl -f https://api.example.com/todos?page=1
```

---

## The wrong way to learn the compiler and internals: trial and error. The right
way: this chapter, then one incident-free review call. 🧠 Once `dist/main.js`
boots clean, changes nothing at runtime, and dies gracefully at SIGTERM, you're
production-shaped.

---

*Previous: [07-nestjs-production-ready.md](07-nestjs-production-ready.md) — config,
Swagger, health, Docker, deployment.*