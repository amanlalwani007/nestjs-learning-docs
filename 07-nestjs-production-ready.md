# 07 — Production-Ready App: Config, Swagger, Health, Docker, Websockets, Deploy

Everything you need *before* the deployment button. This chapter glues chapters
02–06 into a shippable shape — config discipline, API docs, health endpoints,
containerization, plus the two "advanced but inevitable" next steps
(WebSockets, microservices/queues). Chapter 08 does the compiler & internals
deep-dive with the full preflight checklist.

---

## 1. Configuration — one source of truth

```bash
npm i @nestjs/config
```

```ts
// app.module.ts
import { ConfigModule } from '@nestjs/config';
import { validate } from '../src/common/config/env.validation';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,          // ConfigService injectable anywhere
      envFilePath: `.env.${process.env.NODE_ENV ?? 'development'}`,   // .env.production etc
      validate,                // 🛡️ fail fast on typos/missing vars (below)
    }),
  ],
})
export class AppModule {}
```

Decision-grade points:

- **Validate at boot**: a hand-rolled function or joi/zod — running with a
  misspelled `DB_HST` env is how incidents start. Example (lightweight, no deps):

```ts
// src/config/env.validation.ts
export function validate(config: Record<string, unknown>) {
  const required = ['DATABASE_URL', 'JWT_SECRET', 'REDIS_URL'];
  const missing = required.filter((k) => !config[k]);
  if (missing.length > 0) {
    throw new Error(`Missing required env: ${missing.join(', ')}`);
  }
  return config;
}
```

- **Never hardcode** values inside modules: read via `ConfigService` in
  `useFactory` (the pattern from 02/04/05).
- `.env.example` committed with dummy values so the next engineer boots in 60s.

---

## 2. OpenAPI / Swagger — documentation nobody has to beg for

```bash
npm i @nestjs/swagger
```

```ts
// main.ts
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';

const config = new DocumentBuilder()
  .setTitle('Todos API')
  .setVersion('1.0')
  .addBearerAuth()                       // Authorization: Bearer — wires with JWT guard
  .build();

const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('api-docs', app, document);   // → /api-docs UI
```

Annotate DTOs — this is what makes the swagger *useful* instead of *noise*:

```ts
// dto/create-todo.dto.ts
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';

export class CreateTodoDto {
  @ApiProperty({ example: 'buy milk', maxLength: 200 })
  title: string;

  @ApiPropertyOptional({ default: false })   // PATCH-style docs
  done?: boolean;
}
```

Production: ship the docs at `/api-docs` **behind auth or off by env**
(`NODE_ENV !== 'production' || ALLOW_DOCS=true`). Swagger UI + `protection` via
your JWT guard works too — or simply disable the route in prod.

---

## 3. Health check — the probe your orchestrator needs

```bash
npm i @nestjs/terminus
```

Liveness vs readiness is the distinction that prevents "DB down, pods crash-looping":

```ts
// src/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';
import { HealthCheck, HealthCheckService, TypeOrmHealthIndicator, MemoryHealthIndicator, HealthIndicatorFunction } from '@nestjs/terminus';

@Controller('health')
export class HealthController {
  constructor(
    private readonly health: HealthCheckService,
    private readonly db: TypeOrmHealthIndicator,
    private readonly memory: MemoryHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([
      () => this.db.pingCheck('database'),           // 🧨 readiness: DB reachable?
      () => this.memory.checkHeap('memory_heap', 200 * 1024 * 1024),  // < 200MB heap
    ]);
  }

  // k8s uses TWO endpoints:
  // liveness: /health — process up		 (no deps)
  // readiness: /health/ready — DB+Redis OK	(removes pod from LB when deps down)
}
```

- Define at least: `/health` (200 = process up) and `/health/ready`
  (DB/Redis/caches reachable). Docker HEALTHCHECK & k8s probes can then use them.
- `terminus` covers TypeORM, Redis (ioredis), HTTP, BullMQ — all your deps,
  each its own indicator; timeout each (default 1000ms) so a hung DB fails fast.

---

## 4. Containerize — the Docker file that won't embarrass you

```dockerfile
# ---------- build stage ----------
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci                                    # locked installs — never "npm install"
COPY . .
RUN npm run build                             # tsc CI build

# ---------- runtime stage ----------
FROM node:22-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build /app/package*.json ./
COPY --from=build /app/dist ./dist
RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force   # only prod deps
USER node                                     # 🛡️ non-root
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

Three things every review will look for: **multi-stage**, **`npm ci`**,
**non-root + prod-only deps**. (And `.dockerignore` → node_modules, .git, test,
dist being rebuilt.)

### Docker Compose for local dev (DB+Redis in seconds)

```yaml
# compose.yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
volumes:
  pgdata:
```

---

## 5. Deployment — the boring way (which is the right way)

Order of preference; you will live in k8s-land quickly:

1. **Container registry + orchestrator (k8s / ECS / GKE)** — replicas, probes,
   rolling update — the standard.
2. **Single VM + PM2/Docker restart policies** — fine until you scale; keep
   graceful shutdown (08) so rolling needs no work later.
3. Node's built-in **cluster** — scale = more container replicas (`--replicas`),
   not more threads per pod.

Everything from 08's checklist is the diff between #1 and #2 on Day 2.

---

## 6. The two roads ahead (when the app outgrows HTTP)

### 6.1 Real-time: WebSockets (gateways)

```bash
npm i @nestjs/websockets @nestjs/platform-socket.io
```

```ts
// chat/chat.gateway.ts
import { WebSocketGateway, SubscribeMessage, MessageBody } from '@nestjs/websockets';

@WebSocketGateway({ cors: true })         // every handler is a socket event
export class ChatGateway {
  @SubscribeMessage('message')
  handleMessage(@MessageBody() data: { text: string }) {
    return { event: 'echo', data };       // same class, same DI — wins
  }
}
```

Gateway = the same DI world; `@WebSocketGateway()` classes can inject services
and share game state. Authentication of sockets: JWT via handshake headers &
a guard that implements `CanActivate` against `context.switchToWs()` (see 03).

### 6.2 Services & microservices (only when you *need* them)

- **In-process first**: one Nest app, modules, BullMQ queues (04 §8) — the
  monolith is the right answer 90% of the time.
- **When you split**: `@nestjs/microservices` — TCP/RMQ/Kafka transports,
  same pattern, `@Transport('tcp')` on producers, consumers are `@Subscribe`
  handlers in the same DI container.
- Never build microservices to avoid a messy module. Build them when *teams,
  ownership, or scale* demand it. (Yes — you read that right.)

---

## 7. The 5-minute production recap

```
ConfigModule (isGlobal, validate) 
   + Swagger on /api-docs 
   + /health + /health/ready (terminus)
   + Docker multistage, npm ci, non-root
   + graceful shutdown (enableShutdownHooks + onModuleDestroy closes deps)
   + logs to stdout JSON (06), metrics endpoint, Sentry
   = ship.
```

> 🔧 Capstone: your `my-app` from chapters 02–06 now has auth, validation, a DB,
> tests, logging. Add: ConfigModule w/ validation, Swagger, health controller,
> the Dockerfile. Then deploy to Render/Railway/Fly (free tiers) and watch
> `/health/ready` turn green — you have a production Nest app.

---

*Next: [08-nestjs-compiler-and-internals.md](08-nestjs-compiler-and-internals.md) —
compiler pipeline & runtime internals, the full preflight checklist. Read both
before your first prod on-call.*