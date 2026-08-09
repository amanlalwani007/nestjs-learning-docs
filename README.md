# NestJS + TypeScript — Complete Learning Path (Go / Java / Python background)

A curated, production-oriented learning doc. You already know statically-typed backend
development (Go, Java, Python), so this skips "what is a server" and goes straight to
*how NestJS thinks*, what maps 1:1 to frameworks you know, and what bites you in production.

**Versions this guide targets (verified Aug 2026):**

| Piece        | Version                | Notes                                |
| ------------ | ---------------------- | ------------------------------------ |
| Node.js      | 22 LTS / 24 LTS        | You have v24.16.0 — fine             |
| NestJS       | **11.x** (latest, e.g. 11.1.28) | v12.0.0 in alpha (Q3 2026): native ESM, Vitest default, `schema:` option for Zod in route decorators, Rspack replaces Webpack. APIs in this guide (v11) will keep working; big v12 deltas will be ESM + tooling, not architecture. |
| TypeScript   | 5.x                    | `strict: true` everywhere            |

---

## File map — read in this order

| # | File                                | What you learn                                        | Est. time |
| - | ----------------------------------- | ----------------------------------------------------- | --------- |
| 0 | `README.md` (this)                  | Map your existing knowledge to Nest                   | 15 min    |
| 1 | [`01-typescript-essentials.md`](01-typescript-essentials.md) | TS type system, decorators, modules — the 20% used daily | 1–2 h  |
| 2 | [`02-nestjs-foundations.md`](02-nestjs-foundations.md)       | Modules, controllers, services, DI — build your first app | 2–3 h   |
| 3 | [`03-nestjs-request-lifecycle.md`](03-nestjs-request-lifecycle.md) | Middleware → Guards → Interceptors → Pipes → Filters, custom decorators | 2–3 h |
| 4 | [`04-nestjs-data-and-validation.md`](04-nestjs-data-and-validation.md) | DTO validation, TypeORM vs Prisma, migrations, transactions, caching | 3–4 h |
| 5 | [`05-nestjs-auth-and-security.md`](05-nestjs-auth-and-security.md) | JWT auth, Passport, roles, rate limiting, helmet, CORS | 2–3 h |
| 6 | [`06-nestjs-testing-and-observability.md`](06-nestjs-testing-and-observability.md) | Unit + e2e testing (Jest), structured logging | 2 hrs |
| 7 | [`07-nestjs-production-ready.md`](07-nestjs-production-ready.md) | Config, Swagger, health, Docker, queues, deployment, the final checklist | 2 hrs |
| 8 | [`08-nestjs-compiler-and-internals.md`](08-nestjs-compiler-and-internals.md) | How TS → dist (tsc/SWC), Nest runtime internals, the full pre-production checklist | 2 hrs |
| 9 | [`09-nestjs-opentelemetry-and-grpc.md`](09-nestjs-opentelemetry-and-grpc.md) | OpenTelemetry (traces/metrics), gRPC services & typed clients | 2–3 hrs |

Read in order; 💡 chapter 08 is the last mile before your first prod deploy —
read it the day before you ship, not while you code. Chapter 09 is for the week
your app becomes *several apps* (split a monolith or the first multi-service
event — not before).

Do the exercises per chapter — each chapter ends with a "try this" that builds on the
previous, so by file 07 you've written a small production-shaped app.

---

## Your knowledge maps onto Nest directly — no new paradigms

NestJS is, essentially, **Spring for TypeScript** (it's the framework's own inspiration:
Angular for the frontend, Spring-style DI for the backend). You will feel at home.

| Go / Java / Python skill                      | In NestJS                                                              |
| --------------------------------------------- | ---------------------------------------------------------------------- |
| Spring `@Controller` / Gin handler            | `@Controller` + method decorators (`@Get`, `@Post`, `@Body`…)          |
| Spring DI (`@Component`, constructor inject)  | `@Injectable()` providers, constructor injection, Nest DI container    |
| Spring `application.yml` + `@Value`           | `@nestjs/config` + `ConfigService` (`ConfigModule.forRoot()`)          |
| JPA/Hibernate `@Entity`, repositories         | **TypeORM** (JPA-like) or **Prisma** (schema-first, safer)             |
| Spring `@RestControllerAdvice` + `@ExceptionHandler` | Exception filters (`@Catch`, `ExceptionFilter`)                 |
| Spring Security filter chain                  | Guards + middleware (JWT AuthGuard, ThrottlerGuard)                    |
| Spring AOP / Python decorators                | Interceptors (RxJS-based)                                              |
| Go Gin/Echo middleware, `Use(Logger())`       | Nest middleware (`NestMiddleware`) — and global middleware             |
| DTO validation (Bean Validation / Pydantic)   | `class-validator` + `class-transformer` DTOs + `ValidationPipe`        |
| `gin.BindJSON` + manual checks                | You'll want the ValidationPipe day one                                 |
| Ruby-style Rack / Django middleware           | Middleware + pipes + guards (ordered pipeline, §03)                    |
| FastAPI `Depends()` / Python DI frameworks    | Same idea — providers with `Scope.DEFAULT / REQUEST / TRANSIENT`       |
| Go goroutines + `context.Context`             | Async/await + `AsyncLocalStorage` (see 03 for request context)         |
| Go interfaces for mocking in tests            | TS structural typing + Nest `TestingModule` overrides (beautiful)      |
| Python logging / loguru                       | `nestjs-pino` (structured JSON logs, a must in prod)                    |

## Spring-like architecture every Nest app has

```
Request → Middleware → Guards → Interceptors → Pipes → Controller → Service → (Repo/DB)
                                             │
                     Exception Filter ←──────┴── errors
                     Response ← Interceptor (post) ← Controller result
```

Everything is a **provider** (Injectable class) resolved by the DI container,
registered in **modules**, wired with **decorators**. Once you accept that, Nest
is mostly vocabulary.

## Before you start: tooling setup (2 minutes)

You already have Node 24 + npm 11.

```bash
# Corepack (comes with Node) or npm i -g to get the Nest CLI:
npm i -g @nestjs/cli@latest        # check: nest --version (expect ^11)

# Optional but recommended: a Node version manager for projects
# On Windows: https://github.com/coreybutler/nvm-windows

# Repo hygiene: prettier + eslint live in every nest new scaffold already
```

From here on, the terminal is your main tool — every chapter builds runnable code.

## Running every snippet

- Chapter 01 (pure TS): `npm i -D typescript tsx` then `npx tsx file.ts`
- Chapter 02+: `nest new <app>` — scripts: `npm run start:dev`, `npm run build`, `npm run test`
- All `curl` examples assume you're on `http://localhost:3000`

## Conventions used in this guide

- `TS -> code` blocks are complete and runnable when installed per instructions
- `1L ->` annotations inside code: numbered, explained below the block
- Sections end with **Strengthen it**: exercises marked 🔧 (build), 🧠 (reason), 🐛 (bug hunt)

---

## The one-paragraph philosophy

TypeScript is **Java-without-the-ceremony**: compile-time checking, optional
generics, structure-typed (not nominal) types, and an `any` escape hatch you
should never touch. NestJS is **Spring's architecture applied to an event loop**: a
DI container, modules, proxies in the request pipeline, and RxJS observables
borrowed from the front-end world. The two together give you a framework where
*a correct status code, validation, auth, logging, and retries are one decorator
away* — but everything is explicit enough that nothing is magic. The rest of this
guide makes all of that measurable.

---

*Next: [01-typescript-essentials.md](01-typescript-essentials.md)*