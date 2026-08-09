# 02 — NestJS Foundations: Modules, Controllers, Providers & DI

By the end you will have built a working CRUD API by hand — not copy-pasted — and
you will understand why every Nest file looks the way it does. This chapter is the
foundation; everything in 03–07 composes on top of it.

---

## 1. Scaffold the app (Read-along: run these commands)

```bash
nest new todos-app --package-manager npm --strict
cd todos-app
nest generate resource todos          # answer "REST API", "Yes, generate CRUD entry points"
```

What you get:

```
todos-app/
├─ src/
│  ├─ main.ts                 # bootstrap: NestFactory.create, listen
│  ├─ app.module.ts           # root module — imports everything
│  ├─ app.controller.ts       # root controller (GET /)
│  ├─ app.service.ts
│  └─ todos/                  # generated feature module 🎉
│     ├─ todos.module.ts
│     ├─ todos.controller.ts  # route handlers
│     ├─ todos.service.ts     # business logic (DI-injected, testable)
│     ├─ todos.entity.ts?    # only if you picked a DB in the prompt
│     └─ dto/                # create-todo.dto.ts, update-todo.dto.ts
├─ test/                      # jest e2e specs (supertest)
├─ package.json, tsconfig*.json, nest-cli.json, eslint.config.mjs
└─ README.md
```

Run it:

```bash
npm run start:dev        # ts-node + watch — your daily driver (like air/gowatch)
npm run build            # tsc → dist/
npm run start:prod       # node dist/main.js
curl http://localhost:3000/todos
```

`main.ts` — the bootstrap (like Spring's `Application.run` + servlet container):

```ts
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);      // 1L
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

1L —— creates the full app graph: all modules, providers, connection — like
`ApplicationContext.refresh()` in Spring. It chooses **Express** by default;
`NestFactory.create(AppModule, { cors: true })` for options, or `NestFactory
.create<NestExpressApplication>(...)` to type the adapter (better autocomplete).

**Your first habit:** add to `bootstrap()` before `listen()`:

```ts
app.setGlobalPrefix('api');                // /api/todos — version-free, standard
app.enableShutdownHooks();                 // graceful SIGTERM/SIGINT (prod!)
```

---

## 2. The Module — Nest's "package" (like a Go package / Java module)

```ts
// src/todos/todos.module.ts
import { Module } from '@nestjs/common';

@Module({
  imports: [],            // other modules whose exports we need
  controllers: [TodosController],
  providers: [TodosService],      // everything injectable in THIS module
  exports: [],            // what other modules may inject from us
})
export class TodosModule {}
```

Mental model (Java): **a module = a Spring `@Configuration` class scope** —
"which beans exist here, which are visible outside". Rules:

- Providers are **scoped to their module** unless exported (`exports`) or the module
  is `@Global()`.
- A module that imports another can inject the exported providers **of that module** there.
- Nest resolves the whole graph at boot → mistakes (missing/duplicate providers) fail **at startup, never at runtime**. This is the good part of Spring and the same here.

Root modules:

```ts
// src/app.module.ts
import { Module } from '@nestjs/common';
import { TodosModule } from './todos/todos.module';

@Module({ imports: [TodosModule] })    // ← the composition root
export class AppModule {}
```

**Feature-module discipline** (production rule of thumb):
- One module per domain slice (users, orders, billing…). Never a fat app.module.
- Controllers → this module only. Cross-feature logic → service, or a shared `@Global()` lib module.
- **Never** put a controller in a child module without `exports` for its service — unless intentional.

---

## 3. Controllers — handling HTTP (like Gin handlers / Spring @RestController, minus the XML ceremony)

```ts
// src/todos/todos.controller.ts
import { Controller, Get, Post, Body, Param, Patch, Delete, HttpCode, HttpStatus, Query } from '@nestjs/common';
import { CreateTodoDto } from './dto/create-todo.dto';
import { UpdateTodoDto } from './dto/update-todo.dto';
import { TodosService } from './todos.service';

@Controller('todos')                                // 1L
export class TodosController {
  constructor(private readonly todosService: TodosService) {}   // 2L

  @Post()                                            // 3L
  create(@Body() dto: CreateTodoDto) {               // 4L
    return this.todosService.create(dto);            // 5L
  }

  @Get()
  findAll(@Query('page') page = '1', @Query('limit') limit = '10') {  // 6L
    return this.todosService.findAll(+page, +limit);
  }

  @Get(':id')                                        // 7L
  findOne(@Param('id') id: string) {
    return this.todosService.findOne(+id);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateTodoDto) {
    return this.todosService.update(+id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.todosService.remove(+id);
  }
}
```

1L —— prefix; route `GET /todos/:id` etc.
2L —— **constructor DI** — the `@Injectable` service. No `new` anywhere.
3L–6L —— HTTP verbs; query strings like Go's `c.Query()`; `@Param`, `@Body`, `@Query` — those are *param decorators* mapping request parts to params, Spring-style.
7L —— path params. Everything comes **as string** from Express — `+id` is a
stopgap; switch to `ParseIntPipe` (03) for production.

Return values are **auto-serialized to JSON and returned as 200** (or 201 for `POST`,
Nest is Express-conventional). Throw exceptions, don't return error objects:

```ts
throw new NotFoundException(`todo #${id} not found`);   // → 404 JSON automatically
```

Most-used built-in exceptions (`@nestjs/common`): `BadRequestException (400)`,
`UnauthorizedException (401)`, `ForbiddenException (403)`, `NotFoundException (404)`,
`ConflictException (409)`, `UnprocessableEntityException (422)`, plus
`HttpException('msg', HttpStatus.X)` for anything custom. These become part of the
**global exception filter** discussion in 03.

> 🧠 *Why is controller thin?* In Go you'd put logic in the handler; in Nest the
> controller is a **binding layer** — parsing, extracting user, calling the
> service, throwing `HttpException`. Business rules live in services, where they
> can be unit-tested without HTTP.

---

## 4. Services & Providers — where the logic lives

```ts
// src/todos/todos.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateTodoDto } from './dto/create-todo.dto';
import { UpdateTodoDto } from './dto/update-todo.dto';

export interface Todo { id: number; title: string; done: boolean }

@Injectable()                                        // 1L
export class TodosService {
  private todos: Todo[] = [];                        // in-memory for chapter 02
  private seq = 1;

  create(dto: CreateTodoDto): Todo {
    const todo: Todo = { id: this.seq++, ...dto };
    this.todos.push(todo);
    return todo;
  }
  findAll(page: number, limit: number): { items: Todo[]; total: number } {
    const start = (page - 1) * limit;
    return { items: this.todos.slice(start, start + limit), total: this.todos.length };
  }
  findOne(id: number): Todo {
    const t = this.todos.find((x) => x.id === id);
    if (!t) throw new NotFoundException(`Todo ${id} not found`);
    return t;
  }
  update(id: number, dto: UpdateTodoDto): Todo {
    const t = this.findOne(id);
    return Object.assign(t, dto);                    // partial update, spread
  }
  remove(id: number): void {
    const idx = this.todos.findIndex((x) => x.id === id);
    if (idx === -1) throw new NotFoundException(`Todo ${id} not found`);
    this.todos.splice(idx, 1);
  }
}
```

1L —— marks the class as a *provider*: Nest instantiates & owns it (singleton by default).

**That is Nest's DI.** Constructor-inject everything; never `new` a provider inside
another provider. When you swap the in-memory array for TypeORM in 04, **zero files
change outside `todos.module.ts`** — that's the point of the container.

---

## 5. DI deep-dive — the 20% of Nest that 80% of interview questions come from

### 5.1 Provider syntaxes — you'll see all four

```ts
// A) class provider (99% of the time)
@Module({ providers: [TodosService] })

// B) value provider — config/singletons not owned by Nest
@Module({ providers: [{ provide: 'MAX_ITEMS', useValue: 500 }] })
// consume: constructor(@Inject('MAX_ITEMS') private maxItems: number)

// C) factory providers — async creation (DB pools, SDKs) — useFactory may be async
@Module({
  providers: [{
    provide: 'REDIS',
    useFactory: async () => createRedisClient(),   // can be async!
    inject: [ConfigService],                        // factory args injected
  }],
})

// D) existing provider — re-exposing/aliasing
@Module({ providers: [{ provide: 'CachedTodoRepo', useExisting: TodosService }] })
```

For everyday services you'll mostly write `[TodosService]`. Use `useFactory` for
anything that needs connection/config (TypeORM in 04).

### 5.2 Core rules (the "whys" that save hours)

- **Singletons by default** (static-scoped). State leaks are your responsibility:
  never hold per-request state in a provider property *(use `REQUEST` scope — §5.4)*.
- **Circular imports** (`A -> B -> A`) crash bootstrap with a whiny error:
  fix → `forwardRef`:
  ```ts
  constructor(@Inject(forwardRef(() => B)) private b: B) {}
  ```
  ForwardRef is a sign of design smell — refactor whenever possible.
- **`@Optional()`** — inject if present, else `undefined`: `constructor(@Optional() @Inject('LOGGER') private logger?: ILogger)`.
- **`@Global()` module** exports its providers app-wide (ConfigModule, LoggerModule — most libs do `forRoot()` global).

### 5.3 Injection scopes — DEFAULT vs REQUEST vs TRANSIENT

```ts
@Injectable({ scope: Scope.REQUEST })   // new instance per request
export class RequestLogger { ... }
```

| Scope        | Instance lifecycle                       | When to use                          |
| ------------ | ---------------------------------------- | ------------------------------------ |
| `DEFAULT`    | singleton, lazy, app-wide                | 99% of service classes — never change unless forced |
| `REQUEST`    | fresh per inbound request                | per-request context (tenant, User) — **but beware of the propagation cost** (below) |
| `TRANSIENT`  | fresh per injection site                 | stateful scratch objects |

☠️ **Beware (production):** any provider *injected into* a REQUEST-scoped or
transient provider becomes request-scoped too (propagation). It turns singletons
(DB pools, cached config, logger) into per-request allocations → **massive perf &
memory cost**. Only inject Request-scope state where required; prefer `@Inject(REQUEST)`
+ `AsyncLocalStorage` (03 § custom decorators) for the same job with zero scope churn.

### 5.4 ModuleRef / get any provider from code

```ts
constructor(private moduleRef: ModuleRef) {}
async onModuleInit() {
  const s = this.moduleRef.get(TodosService);   // by token
}
```

Rarely needed — but handy in schedulers/cron jobs and standalone bootstrap code.

---

## 6. Lifecycle hooks — you'll write 3 of them

```ts
import { Injectable, OnModuleInit, OnModuleDestroy, BeforeApplicationShutdown } from '@nestjs/common';

@Injectable()
export class CacheWarmer implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {      // after DI resolved; DB pools, warm caches — like Spring @PostConstruct
    await this.redis.connect();
  }
  async onModuleDestroy() {   // graceful shutdown on exit — @PreDestroy
    await this.redis.quit();
  }
}
```

Order: `onModuleInit` (all, in parallel) → service ready → `beforeApplicationShutdown`
→ `onApplicationShutdown`. Put **graceful-closing resources** (DB pools, BullMQ,
Redis, NATS) in `onModuleDestroy`.

---

## 7. Bring it together — you now have a running API

```bash
nest new todo-app --strict && cd todo-app
nest generate module todos
nest generate controller todos
nest generate service todos
```

Then paste the code from this chapter (controllers, a service, a module that
`imports: []`, `controllers: [TodosController]`, `providers: [TodosService]`),
add `TodosModule` to `app.module.ts` and you own an API:

```
POST   /todos          {"title":"buy milk"}
GET    /todos?page=1&limit=10
GET    /todos/3        → or 404
PATCH  /todos/3        {"done":true}
DELETE /todos/3        → 200
```

> 🔧 Try it: `npm run start:dev`, hit the endpoints with curl. Then *make a bug*:
> remove `providers: [TodosService]` from the module and start — read the
> bootstrap error carefully. That message is now your friend.

---

## 8. NestCLI — commands you'll live in

```bash
nest generate <type> <name>     # controller, service, module, guard, pipe,
                                # interceptor, filter, middleware, decorator, class
nest g resource users --rest    # full CRUD module incl. DTOs + specs (heavy usage)
nest build                      # → dist/
nest start --watch              # dev mode
nest info                       # versions/diagnostic
```

Pro tips: always `--no-spec` for one-off scaffolding then write your own tests;
`nest g resource` at the start of a feature is behind 90% of real projects.

---

### 💡 Chapter summary (put on one sticky note)

> **@Module** = scope; **@Injectable** = managed bean; **constructor DI** = wiring;
> controller binds & validates; service owns logic; exceptions are `HttpException`
> family; modules export what others may use. Every Nest pattern from here is a
> leaf on this tree: an injectable **provider** + a **decorator** hooking it into
> the request pipeline.

---

*Next: [03-nestjs-request-lifecycle.md](03-nestjs-request-lifecycle.md) — Guards,
Interceptors, Pipes, Filters, middleware and custom decorators.*