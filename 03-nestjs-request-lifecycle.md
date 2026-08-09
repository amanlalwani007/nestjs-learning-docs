# 03 — The Request Pipeline: Middleware → Guards → Interceptors → Pipes → Filters

This is Nest's superpower and the part that maps exactly to Spring Security's filter
chain / Gin's middleware / Django's middleware stack. When you finish this chapter
you'll be able to *read any Nest app* — because 90% of framework code you'll see in
the wild is one of these five building blocks, in different hats.

---

## 1. The flow (memorize this diagram)

```
Request
  │
  ▼
Middleware ── (Express-level: body parsing, CORS, helmet, logging)
  │
  ▼
Guards          — "can this request proceed at all?" (auth / role / throttle)
  │  (reject → exception → Filter)
  ▼
Interceptors    — pre: mutate/validate the request, start timers
  │
  ▼
Pipes           — transform + validate parameters (body, query, params)
  │
  ▼
Controller → Service → (DB)
  │
  ▼
Interceptors    — post: transform the response (wrap into envelope, log time)
  │          error thrown anywhere →
  ▼
Exception Filters — map error → status code + HTTP body
  │
  ▼
Response
```

Key mental notes, cross-checked with Java/Go:

| Nest concept          | Java/Go/Python equivalent              | Runs when                        |
| --------------------- | ------------------------------------- | -------------------------------- |
| Middleware            | Gin middleware / Express `use()` / Spring WebFlux `WebFilter` | before everything, always |
| **Guard**             | Spring Security `Filter` (auth) — *not* a servlet | before execution, after middleware |
| **Interceptor**       | Spring AOP `@Around` / Python middleware manip | around the controller |
| **Pipe**              | Bean Validation / Pydantic coercion | on args (before handler) |
| **Exception filter**  | Spring `@RestControllerAdvice`       | on any error                   |

---

## 2. Middleware — "do something before/after, can see raw req/res"

Everything is a class implementing `NestMiddleware`. Runs on raw Express (less
safe to parse — no Nest DI of request context, no `@Body`).

```ts
// angular pieces: logging middleware (global)
import { Injectable, NestMiddleware, Logger } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';

@Injectable()
export class RequestLogger implements NestMiddleware {
  private logger = new Logger(RequestLogger.name);

  use(req: Request, res: Response, next: NextFunction): void {
    const start = performance.now();
    res.on('finish', () => {
      this.logger.log(`${req.method} ${req.originalUrl} → ${res.statusCode} (${(performance.now() - start).toFixed(0)}ms)`);
    });
    next();
  }
}
```

Module wiring (middleware is *not* a provider — it's bound in the module class):

```ts
@Module({ imports: [TodosModule] })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer): void {
    consumer
      .apply(RequestLoggerMiddleware)
      .exclude('health', 'metrics')     // route strings or { path, method }
      .forRoutes(TodosController);      // or '*' , or { path: 'todos/*', method: RequestMethod.GET }
  }
}
```

**When to use middleware vs guards vs pipes:** middleware is the only one that can
*stop the whole pipeline with no controller involvement*, ideal for:
- IP-based blocking, early CDN-level checks, request id assignment
- raw req/res side effects

Be careful: middleware does **not** have access to the DI scoped context beyond
injected singletons (it is registered module-level, like Plain Express).

**Global middleware outside Nest** (still fine — Express is under the hood):
`app.use(helmet(), compression())`. Direct global pieces: `app.use(...)` in main.ts.

---

## 3. Guards — "is the actor allowed here?" (auth & roles)

Guards run **after middleware, before pipes** — the right place for auth: you want
to 401 before parsing/validating the body. Everybody uses 1–2 guards: an
authentication guard (JWT in 05) and a roles guard.

```ts
// src/common/guards/roles.guard.ts
import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from '@nestjs/common';

@Injectable()
export class ApiKeyGuard implements CanActivate {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    const req = context.switchToHttp().getRequest();
    const key = req.headers['x-api-key'];
    if (key !== 'super-secret') throw new UnauthorizedException('bad api key');
    return true;                      // false = 403 thrown by Nest automatically
  }
}
```

Use per-route or whole-controller:

```ts
@Controller('todos')
@UseGuards(ApiKeyGuard)          // class-level: applies to every handler
export class TodosController {
  @Get('public') getPublic() {}  // still guarded
  @Get('private')
  @UseGuards(ApiKeyGuard)        // method-level; both would apply
  getPrivate() {}
}
```

Read metadata in guards (role pattern — Exercises use this in 05):

```ts
import { Reflector } from '@nestjs/core';
import { ROLES_KEY, Role } from './roles.decorator';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(context: ExecutionContext): boolean {
    const roles = this.reflector.getAllAndOverride<Role[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!roles) return true;                       // no restrictions
    const { user } = context.switchToHttp().getRequest();
    return roles.includes(user.role);              // user set by JWT guard
  }
}
```

---

## 4. Interceptors — "wrap the handler in a function" (RxJS superpowers)

Interceptors are **AOP** in Nest: they wrap `next.handle()` (the rest of the
pipeline → returns an **Observable** — Nest uses RxJS internally). Two jobs:
mutate/pre-transform results, and side effects (logging, timing, caching, retries).

```ts
// example 1 — logging + timing (read-most common in the wild)
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { Observable, tap } from 'rxjs';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const start = Date.now();
    return next.handle().pipe(
      tap(() => console.log(`handled in ${Date.now() - start}ms`)),
    );
  }
}
```

```ts
// example 2 — envelope every response: { data: ..., meta: { ... } }
import { map } from 'rxjs/operators';

@Injectable()
export class TransformInterceptor<T> implements NestInterceptor {
  intercept(_ctx: ExecutionContext, next: CallHandler): Observable<{ data: T }> {
    return next.handle().pipe(map((data) => ({ data })));
  }
}
```

Rx operators you'll actually need: `tap` (logs/side-effects), `map` (transform),
`catchError` (error mapping), `timeout` (deadline enforcement),
`switchMap` (cache-fill-after-hit).

**Reliability interceptor** — timeout every request so a slow service can't hang
the whole pool:

```ts
@Injectable()
export class TimeoutInterceptor implements NestInterceptor {
  constructor(private readonly ms: number) {}
  intercept(_ctx: ExecutionContext, next: CallHandler): Observable<unknown> {
    return next.handle().pipe(timeout(this.ms));
  }
}
// main.ts
app.useGlobalInterceptors(new TimeoutInterceptor(30_000));
```

> 🧠 Nest can show interceptors/guards/pipes/filters **globally** from main.ts, or
> module-scoped via `APP_GUARD` / `APP_INTERCEPTOR` token providers (see sidebar).
> Use `APP_*` for everything that must run across the whole app; global-only
> `useGlobal*()` cannot be tested module-wise. Prefer `APP_*` when possible.

---

## 5. Pipes — transform + validate input (your daily 30%)

Two forms:
1. **built-in transform pipes**: `ParseIntPipe` (returns number), `ParseUUIDPipe`,
   `ParseEnumPipe`, `DefaultValuePipe`, `ValidationPipe`.
2. **custom pipes** — `class-validator` + `class-transformer` covers 99% of needs.

```ts
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {   // 400 if not a number — no `+id`
  return this.todosService.findOne(id);
}

@Get()
findAll(@Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number,
        @Query('limit', new DefaultValuePipe(10), ParseIntPipe) limit: number) {}
```

Custom pipe — validation logic (named "validation" is the canonical Nest example):

```ts
import { ArgumentMetadata, BadRequestException, Injectable, PipeTransform } from '@nestjs/common';
import { validate } from 'class-validator';
import { plainToInstance } from 'class-transformer';

@Injectable()
export class ValidationPipe implements PipeTransform {
  async transform(value: unknown, { metatype }: ArgumentMetadata): Promise<unknown> {
    if (!metatype || !this.toValidate(metatype)) return value;   // 1L

    const object = plainToInstance(metatype, value);              // 2L
    const errors = await validate(object);                        // 3L

    if (errors.length > 0) {
      throw new BadRequestException(
        errors.map((e) => ({ field: e.property, messages: Object.values(e.constraints ?? {}) })),
      );
    }
    return object;                                                // 4L
  }

  private toValidate(metatype: unknown): boolean {
    const types = [String, Boolean, Number, Array, Object];
    return types.includes(metatype as never);
  }
}
```

1L — skip primitives (no metadata).
2L — plain JS object → class instance (enables `class-validator` decorators).
3L — validate against decorators.
4L — return the *class instance* (transformed), not the raw body.

**You will not write this — you will register Nest's built-in `ValidationPipe`
globally** (04 covers the full setup with `class-validator` DTOs).

---

## 6. Exception filters — from thrown error to HTTP response (your controller's second brain)

If an exception is thrown *anywhere* in the pipeline, the filter layer converts it
to an HTTP response. Built-in behavior: `HttpException` → its status + message;
anything else (TypeORM errors! SDK errors!) → **500 with the raw message body** —
a security-hole default (stack traces to clients). So production = custom global filter.

### 6.1 Catch-all global filter (recommended template)

```ts
// src/common/filters/all-exceptions.filter.ts
import { ArgumentsHost, Catch, ExceptionFilter, HttpException, HttpStatus, Logger } from '@nestjs/common';
import { Request, Response } from 'express';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost): void {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    if (status >= 500) this.logger.error(exception, exception instanceof Error ? exception.stack : undefined);

    response.status(status).json({
      statusCode: status,
      message: exception instanceof HttpException ? exception.getResponse() : 'Internal server error',
      path: request.url,
      timestamp: new Date().toISOString(),
      // 🧠 Never include exception.stack here — it leaks internals.
    });
  }
}
```

Register **globally** as the last step of bootstrap:

```ts
// src/main.ts
app.useGlobalFilters(new AllExceptionsFilter());
```

(Or via `APP_FILTER` provider in AppModule for testability from e2e.)

### 6.2 Scoped filters & custom exceptions — the 2nd pattern you'll meet

Nest also lets you catch *specific exception types* with `@Catch(NotFoundException)`.

```ts
@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost): void {
    const res = host.switchToHttp().getResponse<Response>();
    res.status(exception.getStatus()).json(exception.getResponse());
  }
}
```

And custom exceptions carry business meaning (like Java checked exceptions gone
loose):

```ts
// src/users/code-not-found.exception.ts
export class CodeNotFound extends Error {
  constructor(public readonly code: string) {
    super(`Code '${code}' not found`);
  }
}
// somewhere in a service:
throw new CodeNotFound(code);
// global filter: `if (exception instanceof CodeNotFound)` → 422 mapping
```

🧠 **Executive summary**: everything thrown → filters decide the HTTP contract.

---

## 7. Custom param decorators — read the request like `@Request()`

Two kinds. The one you'll write constantly: **param decorators**, DRYing the
"who is this user?" lookup. Guard sets `req.user`; decorator reads it:

```ts
// src/common/decorators/current-user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export const CurrentUser = createParamDecorator(
  (data: string | undefined, ctx: ExecutionContext) => {
    const req = ctx.switchToHttp().getRequest();
    return data ? req.user?.[data] : req.user;   // data = "id" → req.user.id
  },
);
```

Use in any controller:

```ts
@Get('me')
me(@CurrentUser('id') userId: number) {        // 🎉 no plumbing in handlers
  return this.usersService.findOne(userId);
}
```

**+ the metadata decorator** (with `SetMetadata`) for guards (roles in 05):

```ts
export const ROLES_KEY = 'roles';
export const Roles = (...roles: Role[]) => SetMetadata(ROLES_KEY, roles);
```

---

## 8. Request context without REQUEST scope: `AsyncLocalStorage`

Production tip — you want the current user/request-id *anywhere* (logs, services)
without making every provider request-scoped (02 §5.3 warned of the cost). Node
provides `AsyncLocalStorage` (like Go's `context.WithValue`):

```ts
// src/common/context/request-context.ts
import { AsyncLocalStorage } from 'node:async_hooks';
export interface RequestStore { userId?: string; requestId: string; }
export const requestContext = new AsyncLocalStorage<RequestStore>();
```

In a (single, singleton) interceptor: `requestContext.run({ requestId: genId(), userId: ... }, () => next.handle())`, and **anywhere**: `requestContext.getStore()?.userId`. The nest ecosystem does this; the pattern shows up at scale.

---

## 9. Order of execution — smallest word of caution

Pipes → Guards → *handlers* (filters wrap everything). The full documented order:

1. Middleware (global + module)
2. Guards (global → controller → route)
3. Interceptors (pre)
4. Pipes (global → param pipes) **affecting params**
5. Controller handler
6. Interceptors (post)
7. Filters (if error)
8. Response

Remember: **Guards reject → no pipes run → fast 401/403.**

---

## Summary cheat-sheet

| Want to…                         | Use        |
| -------------------------------- | ---------- |
| Inspect/modify every response    | `Interceptor` (`map`) |
| Auth & roles checks              | `Guard` + `Reflector` metadata |
| Rate-limit /  security headers   | Guard(`ThrottlerGuard`, 05) / middleware (helmet) |
| Transform & validate args        | `Parse*Pipe` + `ValidationPipe` |
| Standardize error JSON           | global `ExceptionFilter` |
| Read user/modify req per route   | custom param decorators |
| Per-request context w/o REQUEST scope | `AsyncLocalStorage` |

> 🔧 **Try** — build in your todo app: a `LoggingInterceptor`, a global
> `AllExceptionsFilter` (then throw `NotFound` and see the JSON), and a
> `CurrentUser`-style decorator reading `req.user` (set it manually in the guard
> of 05).

---

*Next: [04-nestjs-data-and-validation.md](04-nestjs-data-and-validation.md) — DTOs,
class-validator, TypeORM & Prisma, migrations, transactions.*