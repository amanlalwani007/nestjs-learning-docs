# 04 — Data: DTOs, Validation, TypeORM, Prisma, Migrations, Transactions

Everything before this chapter works in memory. A real app lives or dies on its
data layer — this is where you'll decide **TypeORM vs Prisma**, learn the
validation patterns that prevent 50% of production bugs, and see the migration
workflow that keeps your schema in sync with code.

---

## 1. DTOs — what the API *accepts* (the contract)

```ts
// src/todos/dto/create-todo.dto.ts
import { IsBoolean, IsNotEmpty, IsOptional, IsString, MaxLength, MinLength } from 'class-validator';

export class CreateTodoDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(200)
  title: string;

  @IsOptional()
  @IsBoolean()
  done?: boolean;
}
```

Register Nest's `ValidationPipe` **globally** in `main.ts` — the single biggest
bug-preventer in Nest apps:

```ts
// src/main.ts
import { ValidationPipe } from '@nestjs/common';

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,                 // 🛡 strip properties w/o decorators
    forbidNonWhitelisted: true,      // 🛡️ reject unknown props (typo detection)
    transform: true,                 // 🚀 plain JSON → instance (enables pipes)
    transformOptions: { enableImplicitConversion: false },  // stay explicit
  }),
);
```

| Flag | What it does | Go/Java analogy |
| ---- | ------------ | --------------- |
| `whitelist` | removes undeclared body props | `json:"-"` × All |
| `forbidNonWhitelisted` | 400 on unknown props | FastAPI `extra="forbid"` |
| `transform` | coerce primitives into the DTO's declared types (`@Type(() => Number)`) | Jackson coercion |

**Validation is at the API edge** — never trust `req.body` raw. DTO per
operation (`CreateXDto`, `UpdateXDto` — use `PartialType(CreateXDto)` from
`@nestjs/mapped-types` for update DTOs).

---

## 2. TypeORM — the JPA you know, in TypeScript

**Install** (`nest new` or manual):

```bash
npm i @nestjs/typeorm typeorm pg class-validator class-transformer
```

### 2.1 Register async (with ConfigService — needs 07, available now, value)

```ts
// src/database/database.module.ts (or app.module imports)
import { TypeOrmModule } from '@nestjs/typeorm';

TypeOrmModule.forRootAsync({
  imports: [ConfigModule],            // ConfigModule must be (@Global()) — see 07
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    type: 'postgres',
    host: config.get('DB_HOST', 'localhost'),
    port: config.get<number>('DB_PORT', 5432),
    username: config.get('DB_USER', 'postgres'),
    password: config.get('DB_PASSWORD', ''),
    database: config.get('DB_NAME', 'todos'),
    entities: [Todo],                       // feature entities — or autoLoadEntities: true
    synchronize: false,                     // 🛡️ NEVER true in prod — use migrations
    logging: config.get('NODE_ENV') === 'development',
    // options for the pool (prod)
    // per-driver pool tuning lives here (maximum poolSize, connection timeout,
    // statement timeout) — tune against your DB's limits, not defaults
  }),
})
```

### 2.2 Entity — JPA-style

```ts
// src/todos/entities/todo.entity.ts
import { Column, CreateDateColumn, Entity, Index, PrimaryGeneratedColumn, UpdateDateColumn } from 'typeorm';

@Entity('todos')
export class Todo {
  @PrimaryGeneratedColumn()           // id serial primary key
  id: number;

  @Index()                            // queries on title? index it
  @Column({ length: 200 })
  title: string;

  @Column({ default: false })
  done: boolean;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

Relations (entity relation diagram of Java JPA you know):

```ts
import { Column, Entity, JoinColumn, ManyToOne, OneToMany, PrimaryGeneratedColumn } from 'typeorm';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true })
  email: string;

  @OneToMany(() => Todo, (todo) => todo.owner)   // Collection<Todo> in Java
  todos: Todo[];
}

@Entity('todos')
export class Todo {
  // ...
  @ManyToOne(() => User, (user) => user.todos, {
    eager: false,    // load relations eagerly on every query? keep false — load via relations: [...]
    onDelete: 'CASCADE',             // FK behavior
    nullable: false,
  })
  @JoinColumn({ name: 'owner_id' })
  owner: User;
}
```

### 2.3 Repository pattern (like Spring Data JPA `JpaRepository`)

```ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Todo } from './entities/todo.entity';

@Injectable()
export class TodosService {
  constructor(@InjectRepository(Todo) private readonly repo: Repository<Todo>) {}

  async create(dto: CreateTodoDto, ownerId: number): Promise<Todo> {
    const todo = this.repo.create({ ...dto, owner: { id: ownerId } });  // object → entity
    return this.repo.save(todo);
  }

  async findAll(page: number, limit: number): Promise<{ items: Todo[]; total: number }> {
    const [items, total] = await this.repo.findAndCount(
      { skip: (page - 1) * limit, take: limit, order: { createdAt: 'DESC' } },
    );
    return { items, total };
  }

  async findOne(id: number): Promise<Todo> {
    const todo = await this.repo.findOne({ where: { id } });
    if (!todo) throw new NotFoundException(`Todo ${id} not found`);
    return todo;
  }

  async update(id: number, dto: UpdateTodoDto): Promise<Todo> {
    const todo = await this.findOne(id);
    Object.assign(todo, dto);
    return this.repo.save(todo);
  }

  async remove(id: number): Promise<void> {
    const res = await this.repo.delete({ id });
    if (!res.affected) throw new NotFoundException(`Todo ${id} not found`);
  }
}
```

- `repo.find({ where, relations, order, skip, take })` — the 80% you use.
- Query builder for the 20%: `this.repo.createQueryBuilder('t').where('t.done = :d', {d:true}).getMany()`.
- **N+1 lookout**: `find({ relations: ['owner'] })` — load joins explicitly.

Helper functions that save your sanity in repos.

---

## 3. Migrations — schema = code, applied safely

`synchronize: false` means **you** own schema changes. Standard workflow (goes
in package.json scripts full):

```bash
npm i -D typeorm-ts-node-commonjs ts-node

# generate: diff entities vs DB → migration file (needs DB running)
npx typeorm-ts-node-commonjs migration:generate data-source.ts src/migrations/AddTitleIndex

# apply
npx typeorm-ts-node-commonjs migration:run -d data-source.ts

# rollback
npx typeorm-ts-node-commonjs migration:revert -d data-source.ts
```

`data-source.ts` (separate from Nest's runtime DB connection):

```ts
// data-source.ts — CLI-only connection (not imported by the app)
import { DataSource } from 'typeorm';
import 'dotenv/config';

export default new DataSource({
  type: 'postgres',
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT),
  username: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  entities: ['src/**/*.entity.ts'],       // pattern, not classes (CLI can't import Nest)
  migrations: ['src/migrations/**/*.ts'],
  migrationsTableName: 'typeorm_migrations',
});
```

**Production rules**: run `migration:run` in a deploy step (CI, before app start),
plan it before code deploy; lock rows on `ALTER` with `LOCK TABLE`; test
migrations in CI against a scratch DB.

---

## 4. Transactions — ACID the Nest way

Two transactions. If you know JPA you'll feel at home:

```ts
import { DataSource } from 'typeorm';

@Injectable()
export class WithdrawalService {
  constructor(
    private readonly dataSource: DataSource,   // inject the DataSource
    @InjectRepository(Account) private accounts: Repository<Account>,
  ) {}

  async transfer(fromId: number, toId: number, amount: number): Promise<void> {
    await this.dataSource.transaction(async (manager) => {     // 1L
      const from = await manager.findOne(Account, { where: { id: fromId } });
      if (!from || from.balance < amount) throw new BadRequestException('Insufficient funds');
      await manager.update(Account, { id: fromId }, { balance: () => `balance - ${amount}` });  // atomic SQL
      await manager.update(Account, { id: toId }, { balance: () => `balance + ${amount}` });
    });   // commit on success / rollback automatically when the block throws
  }
}
```

1L —— `manager` = the EntityManager of this transaction: **all queries inside**.
Use `manager.*` (not `this.repo.*`) — otherwise the queries run on the pool
outside the transaction. This is THE classic Nest crash

**Deadlock caution**: lock rows you update: `.setLock('pessimistic_write')` on
the `findOne`.

---

## 5. Prisma — engineering choice (recommended for most APIs)

TypeORM ≈ Hibernate/JPA (magic everywhere). **Prisma** ≈ schema-first, explicit,
compile-safe — popular with TS teams who want Python-Django-style ergonomics with
zero runtime reflection.

**Why you'd choose Prisma over TypeORM** (or vice-versa):

| Concern                  | TypeORM                          | Prisma                            |
| ------------------------ | -------------------------------- | --------------------------------- |
| Discovery of schema      | Entities in code (magic)         | One `schema.prisma` source of truth |
| Type safety              | Entities are classes — runtime OK but repo methods loosely typed | **Generated client** — queries type-checked |
| Migrations               | CLI + SQL diffs                    | Elegant CLI (`prisma migrate dev`) |
| Relations/N+1            | Lazy/eager footguns               | `include`/`select` explicit |
| Runtime weight           | Less | Slightly more (binary engine, query compiler) |
| Debugging | Harder (raw SQL behind) | `PRISMA_LOG=info` shows SQL |

**Prisma setup (10 minutes):**

```bash
npm i prisma -D && npm i @prisma/client
npx prisma init          # creates prisma/schema.prisma + .env DATABASE_URL
```

```prisma
// prisma/schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
generator client {
  provider = "prisma-client-js"
}
model Todo {
  id        Int      @id @default(autoincrement())
  title     String   @db.VarChar(200)
  done      Boolean  @default(false)
  owner     User     @relation(fields: [ownerId], references: [id])
  ownerId   Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

```bash
npx prisma migrate dev --name init   # creates migration + applies + regenerates client
```

Nest integration — `PrismaService` (the canonical 5-line pattern):

```ts
// src/prisma/prisma.service.ts
import { Injectable, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() { await this.$connect(); }
  async onModuleDestroy() { await this.$disconnect(); }
}
// prisma.module.ts: @Module({ providers: [PrismaService], exports: [PrismaService] })
```

And services just… work, fully typed:

```ts
constructor(private readonly prisma: PrismaService) {}

async create(dto: CreateTodoDto, ownerId: number) {
  return this.prisma.todo.create({ data: { ...dto, ownerId } });   // auto-typed Todo
}
async findAll(page = 1, limit = 10) {
  const [items, total] = await this.prisma.$transaction([
    this.prisma.todo.findMany({ skip: (page - 1) * limit, take: limit, orderBy: { createdAt: 'desc' } }),
    this.prisma.todo.count(),
  ]);
  return { items, total };
}
```

> Both-or. **Rule of thumb for a new production app:** TypeORM if you're comfortable
> with JPA-style entity mapping and want minimal framing; Prisma if you want
> compile-time query safety and bulletproof migrations from the pilot week.

---

## 6. Time: soft deletes, audits, timestamps (production defaults)

- Soft delete often simpler than dev insurance: `@DeleteDateColumn()` in TypeORM
  (or `deletedAt` in Prisma) → `find({ withDeleted: false })` default.
- UpdatedBy/CreatedBy — add via `@CreateDateColumn` / audit interceptor.
- **Always UTC**: `now()` everywhere; store timestamps as `timestamptz`.

---

## 7. Redis / cache — the second fastest win

`@nestjs/cache-manager` wraps `node-cache-manager` (in-memory or Redis):

```bash
npm i @nestjs/cache-manager cache-manager redis
```

```ts
// app.module.ts
CacheModule.registerAsync({
  isGlobal: true,
  useFactory: () => ({ store: redisStore, url: process.env.REDIS_URL, ttl: 60 }), // seconds
});
```

Then per-route caching (idempotent GETs) — the `CacheInterceptor`:

```ts
@UseInterceptors(CacheInterceptor)        // GET responses cached 60s by default
@CacheTTL(300)
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) { ... }
```

**Invalidation discipline** (prod reality): on writes, purge the affected keys —
`@CacheKey`, `@CacheTTL` help; for high-write multi-worker apps, prefer caching at
the service layer with explicit Redis keys over the decorator. Every team learns
this after its first "stale cache" page incident.

---

## 8. Queue — "one day it'll block" → BullMQ

Async background work (emails, jobs, PDFs) belongs in a queue, never in request
handlers. Nest's official wrapper: `@nestjs/bullmq` (BullMQ = tried-and-true in
production, Redis-backed).

```bash
npm i @nestjs/bullmq bullmq
```

```ts
// app.module.ts
BullModule.forRoot({ connection: { host: 'localhost', port: 6379 } });
BullModule.registerQueue({ name: 'emails' });

// processor — a worker component:
@Processor('emails')
export class EmailConsumer extends WorkerHost {
  async process(job: Job<{ to: string; html: string }>): Promise<void> {
    await sendMail(job.data);         // retries/backoff from queue options
  }
}
```

```ts
// producer — in any service:  (Retriable: produce queues, don't block)
@Injectable()
export class NotificationService {
  constructor(@InjectQueue('emails') private emails: Queue) {}
  sendWelcome(email: string) { this.emails.add('welcome', { to: email }, { delay: 0 }); }
}
```

Redis = the glue of production Nest: cache (above), queues, rate limiting (05),
session stores. Budget Redis early; it's the knob for scaling Nest.

---

## 9. Chapter summary

- DTOs + `ValidationPipe(whitelist, forbidNonWhitelisted, transform)` at the edge.
- DB choice: **TypeORM** (`@InjectRepository`, `find/relations/transactions`)
  or **Prisma** (schema-first, generated client, `$transaction`).
- **Migrations are non-negotiable in prod** (`synchronize: false`).
- Transactions: `dataSource.transaction(manager => …)` with row locks for money.
- Cache (Redis) & queues (BullMQ) are standard architecture, not afterthoughts.

> 🔧 Exercise: convert the in-memory `TodosService` from chapter 02 to against
> Postgres with TypeORM (`POST /todos` → insert, `GET /todos?page&limit` →
> `findAndCount`). Then create one `@ManyToOne` relation (Todo→User) and watch
> N+1 disappear with `relations`. Time boxed: 45 minutes.

---

*Next: [05-nestjs-auth-and-security.md](05-nestjs-auth-and-security.md) — JWT, Passport, RBAC, throttling, helmet, CORS.*