# 09 — Advanced Integrations: OpenTelemetry & gRPC

Chapter 08 shipped your app. This chapter is for when your app becomes *several*
apps: distributed tracing across services (OpenTelemetry) and fast, typed
service-to-service calls (gRPC). Read this when you're about to split a
monolith or run 3+ services — not before.

---

## PART A — OpenTelemetry (traces, metrics, logs — vendor-neutral)

### A.1 Why it exists — the mental model

- **Traces** answer "what happened in this request across 6 services?"
  (`trace_id` propagates in headers: `traceparent`).
- **Metrics** answer "how fast / how many / how full?".
- **Logs** answer "what exactly?" — correlated with the trace id.
- The OTel SDK collects this from *instrumentations* (automatic: HTTP, DB,
  queues, gRPC) and sends it via **OTLP** to *any* backend: Jaeger, Tempo,
  Grafana Cloud, Datadog, Honeycomb. You write zero vendor code.

```
[ Nest service ]──OTLP──▶ Collector/backend
   ▲ ▲ ▲
   auto-instrumented: express http, pg, ioredis, bullmq, grpc, prisma
```

Go/Java map: your OTel SDK in Go, Micrometer in Spring Boot — same shape.

### A.2 Install & init (the 5 lines that matter)

```bash
npm i @opentelemetry/sdk-node @opentelemetry/api \
      @opentelemetry/auto-instrumentations-node \
      @opentelemetry/exporter-trace-otlp-http \
      @opentelemetry/resources @opentelemetry/semantic-conventions
# metrics (optional, second half of this part):
npm i @opentelemetry/sdk-metrics @opentelemetry/exporter-metrics-otlp-http
```

```ts
// src/observability/tracing.ts — imported FIRST in main.ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { Resource } from '@opentelemetry/resources';
import { SemanticResourceAttributes } from '@opentelemetry/semantic-conventions';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

export function initTracing(): void {
  const sdk = new NodeSDK({
    resource: new Resource({
      [SemanticResourceAttributes.SERVICE_NAME]: 'todos-api',
      // newer semconv alternative: ATTR_SERVICE_NAME from the same package
    }),
    traceExporter: new OTLPTraceExporter({
      url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT ?? 'http://localhost:4318/v1/traces',
    }),
    instrumentations: [
      getNodeAutoInstrumentations({
        '@opentelemetry/instrumentation-http': { ignoreIncomingPaths: ['/health', '/metrics'] },
      }),
    ],
  });
  sdk.start();     // do this BEFORE NestFactory.create
  process.on('SIGTERM', () => sdk.shutdown());
}
```

```ts
// src/main.ts
import 'reflect-metadata';
import { initTracing } from './observability/tracing';
initTracing();                                    // ← must run before app creation
import { NestFactory } from '@nestjs/core';       // (imports hoist — the call order is what matters)
import { AppModule } from './app.module';
// ... rest of bootstrap
```

**The #1 rule: `initTracing()` before `NestFactory.create()`** — otherwise the
Express/http instrumentations miss every request during bootstrap.

### A.3 What you get automatically (zero-code)

- Every HTTP request → a **trace** (server + client spans on outbound calls)
- DB queries (pg/typeorm/ioredis/prisma via `@prisma/instrumentation`)
- BullMQ jobs, gRPC calls, outgoing fetch/http
- Latency breakdown per span — your incident review becomes "look at the trace"

### A.4 Adding business spans — the Nest-friendly way

Two options:

```ts
// Option 1 — plain OTel API in an interceptor (no new deps)
import { trace, SpanStatusCode } from '@opentelemetry/api';

@Injectable()
export class TracingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler) {
    const span = trace.getActiveSpan();
    span?.setAttribute('http.route', context.getHandler().name);
    return next.handle().pipe(
      tap({ error: () => span?.setStatus({ code: SpanStatusCode.ERROR }) }),
    );
  }
}
```

```ts
// Option 2 — community decorators (nestjs-otel) for method-level spans
@Span('createTodo')                       // named span around this method
async createTodo(dto: CreateTodoDto) { ... }
```

### A.5 Metrics — two honest routes

**Route 1 (fast, Prometheus-native, the 95% case):**

```bash
npm i @willsoto/nestjs-prometheus prom-client
```

```ts
// app.module.ts
import { PrometheusModule } from '@willsoto/nestjs-prometheus';

@Module({ imports: [PrometheusModule.register({ path: '/metrics' })] })
export class AppModule {}
```

Then custom counters in services:

```ts
@Injectable()
export class TodosService {
  constructor(@InjectMetric('todos_created_total') private created: Counter<string>) {}

  async create(dto: CreateTodoDto) {
    // ... insert
    this.created.inc({ env: process.env.NODE_ENV ?? 'dev' });
  }
}
```

**Route 2 (OTel metrics → OTLP, when your backend isn't Prometheus):**
`PeriodicExportingMetricReader` + `OtlpMetricExporter` in the `NodeSDK`
(metricReader) — same SDK, one extra config block.

Either way, the /metrics endpoint + scrape config (Prometheus/k8s ServiceMonitor)
gives you: request rate, latency histogram (p50/p95/p99), error rate, event-loop
lag, and your counters — the 08 checklist's "metrics endpoint" becomes real.

### A.6 Sampling & cost (prod reality)

- Default = sample everything; on high QPS pick a **ratio**:
  `getNodeAutoInstrumentations()` + sampler in `NodeSDK({ sampler: new RatioBasedSampler(0.1) })` or `alwaysOn` + backend sampling at the collector.
- Keep **errors always sampled** (`ParentBased` / collector tail sampling) — the 1%
  incident trace is the one you must not miss.
- Env-driven: `OTEL_TRACES_SAMPLER`/`OTEL_TRACES_SAMPLER_ARG` are standard vars;
  export to Jaeger locally: `docker run -p 16686:16686 -p 4318:4318 jaegertracing/all-in-one:1.5x`

---

## PART B — gRPC (typed, fast, streaming service-to-service)

### B.1 When to use gRPC vs REST

| | REST (Nest default) | gRPC |
| - | ------------------- | ---- |
| Contract | OpenAPI (Swagger) — human-readable | `.proto` — machine-checked, compiled |
| Encoding | JSON | Protobuf (binary, ~3–10× faster, smaller) |
| Streaming | SSE/WebSocket hacks | First-class: unary, server/client/bidi streaming |
| Browser calls | native | needs grpc-web/proxy |
| Tooling | curl, Postman, Swagger UI | grpcurl, grpcui, reflection |

**Decision**: public-facing APIs / SPAs → REST (Nest, as built so far).
**Service-to-service inside your fleet** → gRPC (typed contracts, streaming,
low latency). The classic topology:

```
[SPA] ──REST──▶ [API Gateway (Nest)] ──gRPC──▶ [TodosService]
                                                 [UsersService]
```

### B.2 The contract — `todos.proto`

```proto
// proto/todos.proto
syntax = "proto3";

package todos;

message Todo {
  int64 id = 1;
  string title = 2;
  bool done = 3;
}

message CreateTodoRequest { string title = 1; }

service TodosService {
  rpc CreateTodo (CreateTodoRequest) returns (Todo);
  rpc GetTodo (GetTodoRequest) returns (Todo);
  rpc StreamTodos (Empty) returns (stream Todo);   // server-streaming
}

message GetTodoRequest { int64 id = 1; }
message Empty {}
```

### B.3 Install & wire

```bash
npm i @grpc/grpc-js @grpc/proto-loader
# (transports come from @nestjs/microservices — already a Nest dep)
```

```ts
// src/main.ts — start the gRPC server ALONGSIDE HTTP
import { join } from 'node:path';
import { MicroserviceOptions, Transport } from '@nestjs/microservices';

const grpcApp = app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.GRPC,
  options: {
    package: 'todos',
    protoPath: join(process.cwd(), 'proto', 'todos.proto'),
    url: '0.0.0.0:50051',
    loader: { keepCase: true, longs: String, enums: String, defaults: true, oneofs: true },
  },
});
await app.startAllMicroservices();   // gRPC listens
await app.listen(process.env.PORT ?? 3000);   // HTTP listens
```

### B.4 The server — a controller implements the proto

```ts
// src/todos/todos-grpc.controller.ts
import { Controller } from '@nestjs/common';
import { GrpcMethod } from '@nestjs/microservices';
import { Observable, from, map } from 'rxjs';
import { TodosService } from './todos.service';

@Controller()                                   // no path — gRPC has no routes
export class TodosGrpcController {
  constructor(private readonly todos: TodosService) {}

  @GrpcMethod('TodosService', 'CreateTodo')    // service name, RPC name (explicit)
  async createTodo(data: { title: string }): Promise<Todo> {
    return this.todos.create(data, 0);          // same service, same DI
  }

  @GrpcMethod('TodosService', 'StreamTodos')   // server-streaming
  streamTodos(): Observable<Todo> {
    return from(this.todos.findAll(1, 100)).pipe(map((r) => r.items));   // emits stream
  }
}
```

Mapping rule (saves debugging time): Nest converts RPC names to **camelCase
method names** — pass the RPC name explicitly in `@GrpcMethod('TodosService',
'CreateTodo')` and name the handler `createTodo`. (Or name the method exactly
`CreateTodo` with the second arg omitted.)

### B.5 The client — types flow in from the same proto

```ts
// src/users/users-grpc.client.ts (any consumer)
import { Inject, Injectable, OnModuleInit } from '@nestjs/common';
import { ClientGrpc } from '@nestjs/microservices';
import { lastValueFrom, Observable } from 'rxjs';

export interface TodosGrpcClient {
  CreateTodo(data: { title: string }): Observable<Todo>;
  GetTodo(data: { id: number }): Observable<Todo>;
}

@Injectable()
export class TodosGrpcClientService implements OnModuleInit {
  private svc: TodosGrpcClient;

  constructor(@Inject('TODOS_GRPC') private client: ClientGrpc) {}

  onModuleInit() {                        // typed once, at startup
    this.svc = this.client.getService<TodosGrpcClient>('TodosService');
  }

  async create(title: string): Promise<Todo> {
    return lastValueFrom(this.svc.CreateTodo({ title }));   // Observable → Promise
  }
}
```

Registered via a provider factory (module wiring):

```ts
// todos-grpc.module.ts
@Module({
  providers: [
    { provide: 'TODOS_GRPC', useFactory: () => client({ package: 'todos', protoPath: ... }) },
    TodosGrpcClientService,
  ],
  exports: [TodosGrpcClientService],
})
```

### B.6 Streaming (the real superpower)

| Pattern | Client side | Server side |
| ------- | ----------- | ----------- |
| Unary | `svc.GetTodo({id})` → Promise | `@GrpcMethod` handler |
| **Server-stream** | `svc.StreamTodos({})` → Observable of messages | handler returns `Observable<Todo>` |
| Client-stream | pass a `Subject` into the call | `@GrpcStreamMethod` + `@MessageStream()` arg |
| Bidi | Observable both ways | `@GrpcStreamMethod` + `@MessageStream()` |

For high-volume data (exports, feeds, live aggregations), streams beat 1000
unary calls for the same payload — this is gRPC's killer feature vs REST.

### B.7 Reliability & production notes

- **Deadlines, not timeouts**: pass a deadline per call
  (`svc.GetTodo({ id }, { deadline: Date.now() + 5000 })`) — server can
  propagate it and abort early.
- **Retries** are opt-in: `serviceConfig` retry policy on the channel, or retry
  in your client with jitter + backoff (queue chapter logic, 04 §8).
- **Errors** are typed `grpc-js` status codes (`grpc.status.NOT_FOUND`…); map to
  your global filter (03 §6) for HTTP exposure at the gateway.
- **gRPC reflection** (`grpc.reflection.v1alpha`) + `grpcurl` = your curl for
  proto APIs — enable in dev.
- **OTel**: gRPC is auto-instrumented (A.2) — trace crosses service boundaries
  via `traceparent`/`grpc-trace-bin` metadata automatically. Traces across gRPC
  are *the* reason you adopted both halves of this chapter.
- Keep proto files in one shared package (monorepo lib or npm package) so
  client & server always agree — "the schema is the contract".

---

## Chapter summary

- OTel: 5-line init before NestFactory, auto-instrumented HTTP/DB/queues/gRPC,
  OTLP to any backend; sample intelligently; /metrics via prom-client or OTLP.
- gRPC: proto contract → controller implements it → typed clients from the same
  proto; unary + streaming; deadlines; reflection; OTel propagates across it.
- Together: REST for humans, gRPC for machines, traces for everyone.

> 🔧 Exercise: run `jaegertracing/all-in-one`, init tracing in the 07 app, hit
> endpoints, open Jaeger (`http://localhost:16686`) — see a full trace with DB
> and HTTP spans. Then define a `todos.proto`, expose `GetTodo` over gRPC, and
> call it from a second Nest client app via `grpc-js` typed client.

---

*Previous: [08-nestjs-compiler-and-internals.md](08-nestjs-compiler-and-internals.md) —
compiler pipeline, runtime internals, production checklist.*