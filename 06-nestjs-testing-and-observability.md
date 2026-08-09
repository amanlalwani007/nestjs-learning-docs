# 06 — Testing & Observability

A service with no tests is a liability; a service with tests that never pass in
CI is worse. And the moment it ships, your only eyes are logs. Two halves of the
same professional muscle: **prove it works (testing)** and **see it work
(observability)**.

---

## Part I — Testing (Jest is the default in every `nest new`)

### 1.1 Unit tests — the service in isolation

Nest's testing module gives you a DI container you can **override** (the Go-style
interface-mocking payoff from chapter 01).

```ts
// todos.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { TodosService } from './todos.service';
import { Todo } from './entities/todo.entity';

describe('TodosService', () => {
  let service: TodosService;
  const repo = {
    create: jest.fn(),
    save: jest.fn(),
    findOne: jest.fn(),
    delete: jest.fn(),
    findAndCount: jest.fn(),
  };                                   // fake — structural typing FTW

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        TodosService,
        { provide: getRepositoryToken(Todo), useValue: repo },   // ← the override
      ],
    }).compile();

    service = module.get(TodosService);
  });

  it('creates a todo', async () => {
    repo.create.mockReturnValue({ id: 1, title: 'x', done: false });
    repo.save.mockResolvedValue({ id: 1, title: 'x', done: false });

    const todo = await service.create({ title: 'x' }, 7);

    expect(repo.save).toHaveBeenCalledWith(expect.objectContaining({ owner: { id: 7 } }));
    expect(todo.id).toBe(1);
  });

  it('rethrows NotFound when missing', async () => {
    repo.findOne.mockResolvedValue(null);
    await expect(service.findOne(42)).rejects.toThrow('not found');
  });
});
```

Rules of the game:
- Mock **boundaries** (repo, queue, HTTP client), not your own code.
- Test behavior (calls/return values/throws), not implementation details.
- no `new TodosService(...)` — build the module, `module.get()` returns the
  **same instance** your app would use.

### 1.2 Integration/e2e — the whole app without the network

```bash
# test/e2e — scaffolded by nest new; supertest against the running module
npm run test:e2e
```

```ts
// test/app.e2e-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';

describe('Todos (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = moduleRef.createNestApplication();
    app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }));
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('GET /todos returns 200 []', () => {
    return request(app.getHttpServer())
      .get('/todos')
      .expect(200)
      .expect((res) => expect(res.body).toEqual({ items: expect.any(Array), total: 0 }));
  });

  it('rejects unknown body props', () => {
    return request(app.getHttpServer())
      .post('/todos')
      .send({ title: 'hi', hack: 'x' })
      .expect(400);
  });
});
```

⚠️ Pitfalls (learned every first e2e session):
- `app.init()` — the HTTP server. For e2e, **never** re-register `APP_*` from
  main.ts inside the module — apply global pieces manually.
- **DB isolation**: e2e hits real DB (fine) — truncate between tests
  (`await repo.clear()` or `TRUNCATE ... RESTART IDENTITY CASCADE` in hooks).
  Never reuse mutated state.
- Auth: generate a real token in `beforeAll` (login via the service or sign a
  token directly with your JwtModule config — don't mock the guard in e2e!).
- `supertest` is the whole story: `.expect(status)` everywhere.

### 1.3 CI wiring

```bash
npm ci
npm run lint
npm run test      # unit (Jest) — fast, no DB
npm run build     # tsc — type-check gate
npm run test:e2e  # e2e against test DB (postgres test container)
```

Coverage: `jest --coverage` — but gate on **tests passing**, branches covered on
new logic. `--passWithNoTests` is your enemy: e2e specs exist or CI is broken.

---

## Part II — Observability (logs/errors/metrics)

### 2.1 Logging: the boring correct way

Nest default `Logger` prints lines. Production needs: **JSON lines, request id,
latency, userId, route, status — one line per request**, log rotation/volume
discipline.

**`nestjs-pino`** (the de-facto standard in serious Nest apps):

```bash
npm i nestjs-pino pino-http
```

```ts
// app.module.ts
import { LoggerModule } from 'nestjs-pino';

@Module({
  imports: [
    LoggerModule.forRoot({
      pinoHttp: {
        level: process.env.NODE_ENV === 'production' ? 'info' : 'debug',
        redact: ['req.headers.authorization', 'req.body.password', 'req.body.email'],
        // ✓ plus: transport: { target: 'pino-pretty' } in dev only
      },
    }),
  ],
})
export class AppModule {}
```

Bootstrap becomes monospace JSON per request:

```json
{"level":30,"time":…,"pid":1,"hostname":"…","req":{"id":"…","method":"GET","url":"/todos"},"res":{"statusCode":200,"contentLength":"…"},"responseTime":3.2}
```

Notes that matter:
- `redact` — never log tokens/passwords/PII (and the checklist in 08)
- Keep the logger minimal in dev (`pino-pretty`), strict JSON in prod
- **App boot log** (event-loop busy?) — along with `app.useLogger(app.get(Logger))`
  to hand Nest's internal logs to pino too.

### 2.2 The two hooks that catch silent death

```ts
// main.ts
process.on('unhandledRejection', (reason) => console.error('UNHANDLED REJECTION', reason));
process.on('uncaughtException', (err) => { console.error('UNCAUGHT', err); process.exit(1); });
```

- Rejection = bug; log loudly, don't hide it.
- `uncaughtException` = process state unknown: log everything, `exit(1)`, let
  the orchestrator (PM2/k8s/Docker) restart the pod. Fail fast, always.

### 2.3 Structured business events

Beyond request logs, emit domain events as JSON lines to stdout
(`{ event: 'order.created', orderId, userId, latencyMs … }`) — your logs
platform (Splunk/ELK/Loki) consumes them natively, and high-value rows get
dashboards without app changes.

---

## Part III — Errors that tell the truth

Whole chapter 03 built the filter; obs #4:

- **Never leak**: stack traces, SQL, file paths, DB credentials → the HTTP
  response side is sanitized by the global filter (03 §6).
- Log *everything server-side*: `exception` + `stack`, `requestId` (correlate).
- Add `requestId` to every log line (pino does via `req.id`); pass it down so
  DB/SDK side logs can be joined to the same trace.
- 5xx = objective alert threshold (with 08's monitors); 4xx = config/UX, not pager.

---

## Summary: your CI and prod rings

```
local:  npm run lint && npm run test            (~10s)
PR:     npm run lint && npm run test && build && test:e2e (DB container)
main:   above + docker build + scan
prod:   health probe /metrics + structured logs + pager on 5xx threshold
```

> 🔧 Exercise: add `todos.service.spec.ts` + an e2e for `POST /todos` (2 tests:
> happy 201, invalid body 400). Wire `nestjs-pino` and confirm redact on the
> Authorization header in dev output.

---

*Next: [07-nestjs-production-ready.md](07-nestjs-production-ready.md) — config,
Swagger, health, Docker, deployment.*