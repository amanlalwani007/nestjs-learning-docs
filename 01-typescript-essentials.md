# 01 — TypeScript Essentials (the 20% you use daily in Nest)

You already know Java/Go/Python — so we go fast, focusing only on what NestJS and
day-to-day TS actually touch. Everything here runs under `strict: true`.

> **Setup for this chapter** (throwaway folder):
> ```bash
> npm init -y && npm i -D typescript tsx
> npx tsc --init --target es2022 --module nodenext --strict
> npx tsx hello.ts      # run any file
> ```

---

## 1. The mental model

| Concept              | TS answer                                                        |
| -------------------- | ---------------------------------------------------------------- |
| Compile step         | `tsc` — **type-checking only at build time**; emits JS (no runtime types) |
| Runtime              | Node.js. TypeScript does **not** accelerate or sandbox the runtime. |
| Types                | Structural (duck typing) — `interface Point { x: number }` matches any object with `x`, no nominal identity |
| `any` vs `unknown`   | `any` = disable checks (escape hatch, banned in Nest code); `unknown` = type-safe "some value, must narrow" |
| Erasure              | Interfaces, generics, annotations vanish at compile time. Decorators + `reflect-metadata` survive (how Nest DI works) |

Java analogy: TypeScript types are like Java generics+interfaces but **erased and
checked structurally**; nothing is enforced at runtime unless you add decorators or
runtime validators (class-validator, zod).

---

## 2. Type annotations — the daily 10%

```ts
// primitives
const n: number = 42;
let s: string = "hello";
const b: boolean = true;
const big: bigint = 9007199254740993n;
let maybe: string | null = null;          // union with null — no nullability errors
let anything: unknown = JSON.parse(x);   // parse results are unknown until narrowed

// arrays + tuples
const ids: number[] = [1, 2, 3];
const pair: [string, number] = ["age", 30];   // tuple — fixed shape
const ids2: Array<number> = [1, 2];           // generic sugar, same thing

// objects — structural
type User = { id: number; name: string };
const u: User = { id: 1, name: "ada" };       // no class needed

// functions — annotate params; return type optional but good practice
function add(a: number, b: number): number {   // return type annotation optional
  return a + b;
}
// arrow (the style Nest uses for callbacks)
const add = (a: number, b: number): number => a + b;
```

The compiler infers everything it can. Write annotations when inference is unclear
(parameters, exports) — NestJS relies on *design:type* metadata, so keep types
explicit in constructor params (see §7).

---

## 3. Literal types & unions (narrowing) — the "enum replacement"

```ts
type Role = "admin" | "user" | "guest";      // string literal union
let r: Role = "admin";
// r = "superadmin";  // ❌ compile error

function canDelete(role: Role): boolean {
  // narrowing with a switch — exhaustive check
  switch (role) {
    case "admin": return true;
    case "user":  return false;
    case "guest": return false;
    default: {
      const neverReach: never = role; // TS proves switch covers all cases
      return neverReach;
    }
  }
}
```

Classic Go/Python pattern (isinstance/switch on string) — TS narrows `unknown`/unions
with `typeof`, `instanceof`, `in`, truthiness, or discriminated unions:

```ts
type Result =
  | { ok: true; data: string }
  | { ok: false; error: Error };   // discriminated union — one shared field

function handle(res: Result) {
  if (res.ok) res.data.toUpperCase();   // TS knows only this arm has `data`
  else res.error.message;               // and this only has `error`
}
```

---

## 4. Interfaces vs types & utility types

```ts
interface Foo { x: number }
type Bar = { y: string };

// extension:
interface Foo2 extends Foo { extra: boolean }
type Bar2 = Bar & { extra: boolean };        // intersection — composition

// utility types (the ones you'll use every day in Nest)
type PartialUser = Partial<User>;   // all optional
type PickUser = Pick<User, "id">;   // only id
type OmitUser = Omit<User, "id">;   // everything but id
type ReadonlyUser = Readonly<User>; // shallow immutability only
type MaybeId = User["id"];          // indexed access
type Keys = keyof User;             // "id" | "name"
```

- Prefer `interface` for *exported objects/classes* (Nest DI, controllers), `type` for
  unions, tuples, and local shapes. Both work — team style wins.
- **Generics** work like Java's, with `extends` constraints (`T extends number`):

```ts
function first<T>(arr: T[]): T | undefined { return arr[0]; }
async function fetchData<T>(url: string): Promise<T> {   // JSON parses to unknown → cast
  const res = await fetch(url);
  return (await res.json()) as T;
}
```

`as T` (type assertion) is the escape hatch — used heavily in Nest DTO code and
anywhere the runtime shape is trusted (Redis, JSON APIs external).

---

## 5. Async — Python/Go devs, one mental switch

Node / TS = **single-threaded event loop + Promises**. There are no goroutines and
no threads to spawn; concurrency = `Promise.all`. Blocking the loop (sync IO, heavy
sync loops, `JSON.parse` of huge buffers) stalls *every request*, not just yours —
same discipline as avoiding a global lock in Go.

```ts
async function getUser(id: number): Promise<User> {
  const rows = await db.query("select * from users where id = $1", [id]);
  if (rows.length === 0) throw new NotFoundException(`user ${id} missing`);
  return rows[0];
}

const [a, b] = await Promise.all([getUser(1), getUser(2)]);   // parallel — like WaitGroup
const settled = await Promise.allSettled([getUser(1), getUser(2)]); // never throws whole array

// errors: try/catch works, plus .catch() on promises — used in Nest for fallbacks
try {
  await getUser(id);
} catch (e) {
  if (e instanceof NotFoundError) return null;
  throw e;                              // re-throw: same as Java
}

// 🧠 Don't fire-and-forget async work inside a request: the event loop won't
//    wait for you, and log/cleanup errors vanish. Await or .catch explicitly.
setInterval(() => void work().catch(console.error), 5000);
```

**Practical**: every NestJS handler method is `async`; every DB call is awaited;
your whole backend is futures out of the box. The critical difference vs Go/Java:
**never** let CPU-heavy or sync-FS work run inline (see 07: event-loop tuning).

---

## 6. Objects, destructuring, helpers

```ts
const { id, name: fullName } = user;      // destructure + rename / Go style
const [first] = ids;                      // array destructure
const payload = { ...body, createdAt: new Date() };   // spread — Go's merge
const safe = user.address?.zip ?? "00000";  // optional chaining + nullish coalescing
function log(...args: unknown[]): void {}   // varargs like Go's ...interface{}
Object.entries(u).forEach(([k, v]) => ...); // map over object — Go range
```

- `==` vs `===`: use `===`/`!==` always (unless you really mean `== null`).
- Use `satisfies` / narrow unions aggressively in domain code; avoid `as` except
  at the boundary (parsing, mocks).

---

## 6. Classes — the OOP bit that NestJS actually owns

```ts
class UserService {
  private db: Db;               // private
  protected? ...; public? ...;  // accessors exist but TS defaults public

  constructor(db: Db, readonly logger: Logger) {  // `readonly` param property
    this.db = db;                               // classic manual assignment
  }
  // TypeScript 4.2+ one-line param properties (Nest uses these EVERYWHERE):
  // constructor(private readonly db: Db, protected readonly logger: Logger) {}
}
```

**Parameter properties** → the single most used TS feature in Nest:

```ts
// For a Java dev: this is Spring's constructor DI, in one line:
@Injectable()
export class TodosService {
  constructor(
    private readonly repo: Repository<Todo>,
    private readonly config: ConfigService,
  ) {}                        // fields `repo`, `config` created automatically
}
```

Structural typing means you can mock anything: a fake `{ find(): [] }` satisfies
`Repository<Todo>` — no interface declaration needed ("interfaces for mocking"
like Go's).

---

## 7. Decorators + `reflect-metadata` — the engine of Nest

A decorator is just a **function applied to a class / method / property / parameter**.
NestJS (`@Injectable`, `@Controller`, `@Get`, `@Inject`) is 100% decorators +
metadata. Two kinds:

```ts
// A) Class decorator (Nest: @Controller, @Injectable)
function Sealed(name: string) {          // factory, returns decorator fn
  return (target: any) => {
    Reflect.defineMetadata("kind", name, target);  // store metadata
  };
}
@Sealed("user") class UsersRepo {}

// B) Method decorator (Nest: @Get, @Post, @UseGuards)
function LogIt() {
  return (target: object, key: string, descriptor: PropertyDescriptor) => {
    const original = descriptor.value;
    descriptor.value = function (...args: unknown[]) {
      console.log(`${key} called`);
      return original.apply(this, args);
    };
  };
}
class Svc { @LogIt() save() {} }
```

Why **emitDecoratorMetadata** is needed for Nest DI: without it, TS does **not**
keep constructor parameter types at runtime. With it (tsconfig in any Nest app has
`emitDecoratorMetadata: true, experimentalDecorators: true`), the target class gets
`design:paramtypes` metadata → Nest's container reads it → knows which providers to
inject into your constructor. **This is why Nest constructors must be typed
explicitly** and why circular-import providers need `forwardRef`.

You don't write heavy decorators yourself often — but understanding this is how
you debug "`Nest can't resolve dependencies of the TodosService`".

### When you *will* write your own → the recipe:

```ts
// custom param decorator (see 03, § custom decorators)
const CurrentUser = createParamDecorator((data: unknown, ctx: ExecutionContext) =>
  ctx.switchToHttp().getRequest().user);
```

TL;DR: **every Nest pattern (Guards, Interceptors, Pipes, Filters, Decorators) is a
composable function around a class, introspected at boot.** Once that clicks, Nest
is just Spring/AOP with clearer names.

---

## 8. Modules — CommonJS vs ESM

- Nest 11 default = **CommonJS** (`"module": "commonjs"`), compiled by tsc.
- Nest 12 roadmap moves to native **ESM**; for now, `import x from 'y'` is syntactic
  sugar over require in CJS output.
- Only rules you need to remember: top-level `await` works in ESM but not in the
  compiled CJS; dynamic `import()` works everywhere; don't mix `export default`
  with Nest's named exports style (Nest uses `export class XyzModule {}`).

---

## 9. The TS config you'll see in Nest scaffolds (decode once, forget forever)

```jsonc
// tsconfig.json — additions on top of tsc --init

{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",              // CJS out → Node runs dist/main.js
    "emitDecoratorMetadata": true,     // ↑ critical for Nest DI
    "experimentalDecorators": true,
    "strict": true,                    // noImplicitAny etc on — keep it on
    "esModuleInterop": true,           // import React-style default imports
    "skipLibCheck": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "sourceMap": true,
    "tsBuildInfoFile": "./dist/.tsbuildinfo"
  },
  "include": ["src", "test"],
  "exclude": ["node_modules", "dist"]
}
```

`strict: true` is non-negotiable. If a `nest new` scaffold has it unset — re-enable
(future issues: `any` sneaks in, silent null bugs in prod).

## 10. Where you will get burned (top 5 TS+Node gotchas)

1. **Null/undefined never leave the boundaries without checks** — DTOs validated
   at the API edge (04), config read early with defaults (07).
2. **`as unknown as X` double-casts** are a smell — means your runtime data shape
   is untrusted; validate instead.
3. **Async errors in event handlers / timers** root-cause silently; always
   `.catch`/`try-catch`.
4. **The event loop** — don't do `await` in a `for` loop; use `Promise.all`.
5. **`any` users** — enable ESLint `@typescript-eslint/no-explicit-any` in CI.

---

### 🔧 Exercise — 15 minutes
Write a `decorators-example.ts` that:
1. Has a `@MyLog()` method decorator that logs the duration of each call.
2. A `@RequireRole("admin")` method decorator storing metadata via `reflect-metadata`
   (`npm i reflect-metadata`, import once at top).
3. Run with `npx tsx`, observe metadata in `Reflect.getMetadata("roles", inst, "del")`.

### 🧠 Exercise
Explain to yourself: *why* does Nest need `emitDecoratorMetadata: true`, and why
`forwardRef` is needed for circular provider dependencies? If unclear — reread §7.

---

**Next: [02-nestjs-foundations.md](02-nestjs-foundations.md) — build your first Nest app**