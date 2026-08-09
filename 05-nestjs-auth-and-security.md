# 05 — Authentication, Authorization & Security

The most-copied chapter in every Nest codebase. We build **JWT auth with
Passport**, RBAC with a roles guard, then harden the app: rate limiting,
security headers, CORS, payload limits.

---

## 1. Architecture: stateless JWT (how Go/Java teams do it)

```
POST /auth/login {email,password}
   │
   ▼
AuthService.authenticate() → verify bcrypt/argon2 hash → issue JWT { sub, role, iat, exp }
   │
   ▼
Client stores token (memory/localStorage — NOT cookies w/ CSRF surface)
   │         every request:
   ▼
Authorization: Bearer <token> →  JwtAuthGuard (global APP_GUARD)
   │          strategy extracts + verifies signature + expiry → req.user = payload
   ▼
Controller @CurrentUser() → role check (RolesGuard) → business code
```

Plan: JWT access token (15–20 min), refresh token (days) at login. No sessions in
Node default; scale = same stateless across pods.

### Install

```bash
npm i @nestjs/jwt @nestjs/passport passport passport-jwt argon2
npm i -D @types/passport-jwt
# (alternative hasher: bcrypt — heavier but more battle-tested libs; argon2 is modern and faster)
```

---

## 2. The pieces, one by one

### 2.1 Module — registration (secret from ConfigService, never in code)

```ts
// src/auth/auth.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { UsersModule } from '../users/users.module';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { JwtStrategy } from './jwt.strategy';

@Module({
  imports: [
    UsersModule,                                   // for findByEmail
    PassportModule,
    JwtModule.registerAsync({
      global: true,                                // ✅ single instance for the app
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        secret: config.getOrThrow<string>('JWT_SECRET'),   // fail fast if missing
        signOptions: { expiresIn: config.get('JWT_EXPIRES_IN', '15m') },
      }),
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
  exports: [AuthService],
})
export class AuthModule {}
```

### 2.2 Service — the only place passwords exist

```ts
// src/auth/auth.service.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import * as argon2 from 'argon2';
import { UsersService } from '../users/users.service';
import { User } from '../users/entities/user.entity';

export interface TokenPair { accessToken: string; refreshToken?: string }

@Injectable()
export class AuthService {
  constructor(
    private readonly users: UsersService,
    private readonly jwt: JwtService,
  ) {}

  async hashPassword(plain: string): Promise<string> {
    return argon2.hash(plain, { type: argon2.argon2id });   // 🛡️ argon2id defaults
  }

  async signIn(email: string, password: string): Promise<TokenPair> {
    const user = await this.users.findByEmail(email);
    if (!user || !(await argon2.verify(user.passwordHash, password))) {
      throw new UnauthorizedException('invalid credentials');  // same message for both — no user enumeration
    }
    return { accessToken: await this.issueToken(user) };
  }

  async issueToken(user: { id: number; role: string }): Promise<string> {
    return this.jwt.signAsync({ sub: user.id, role: user.role }, { expiresIn: '15m' });
  }
}
```

**Note number 1:** password hashing stays in the **service layer**, costs tuned
(argon2: `memoryCost` ~64MB / `timeCost` ~2–3), and pre-computation never in the
controller. Details (argon2 is great; avoid pure-MD5/plain text — against every
regulator too.)

### 2.3 The passport strategy — "extract & validate the bearer token"

```ts
// src/auth/jwt.strategy.ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';

export interface JwtPayload { sub: number; role: string; }

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy, 'jwt') {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,                     // honor exp
      secretOrKey: config.getOrThrow<string>('JWT_SECRET'),
    });
  }

  async validate(payload: JwtPayload) {            // → req.user = result
    return { id: payload.sub, role: payload.role }; // 🧠 could re-check DB here
  }
}
```

⚠️ The `validate()` result is attached as **`req.user`** by passport — that's what
`@CurrentUser()` (03 §7) reads.

### 2.4 The guards — global auth + public exemptions

```ts
// src/auth/guards/jwt-auth.guard.ts
import { ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { AuthGuard } from '@nestjs/passport';
import { IS_PUBLIC_KEY } from '../decorators/public.decorator';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private reflector: Reflector) { super(); }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (isPublic) return true;                     // skip auth entirely
    return super.canActivate(context);
  }
}
```

```ts
// src/auth/decorators/public.decorator.ts
import { SetMetadata } from '@nestjs/common';
export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

Wire **globally** (auth on by default — the safe default):

```ts
// app.module.ts
providers: [
  { provide: APP_GUARD, useClass: JwtAuthGuard },    // every route requires auth
  { provide: APP_GUARD, useClass: RolesGuard },      // every route honors @Roles
]
```

Routes stay open only when tagged: `@Public() @Get('ping')`. Everything else is
protected by default — a far safer default than per-route guards.

### 2.5 Roles — RBAC via decorator + guard (Reused from 03)

```ts
// src/auth/decorators/roles.decorator.ts
export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

```ts
@Put(':id')
@Roles('admin')                                              // or ['admin', 'owner']
async replace(@Param('id', ParseIntPipe) id: number, @Body() dto: UpdateTodoDto) {
  if (dto.ownerId !== this.currentUser.id && !this.isAdmin()) throw new ForbiddenException();
  ...
}
```

(The `RolesGuard` implementation lives in 03 §3 — `Reflector.getAllAndOverride`.
Do NOT enforce role checks only in the controller: a missing guard = privilege
escalation; guards first.)

---

## 3. Rate limiting — your cheapest DDOS insurance

```bash
npm i @nestjs/throttler
```

```ts
// app.module.ts
import { ThrottlerModule } from '@nestjs/throttler';
import { ThrottlerGuard } from '@nestjs/throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot([
      { name: 'global', ttl: 60_000, limit: 100 },    // 100 req/min from one IP
    ]),
  ],
  providers: [
    { provide: APP_GUARD, useClass: ThrottlerGuard },   // global by default
  ],
})
export class AppModule {}
```

Per-route overrides (logins deserve tighter limits):

```ts
@Post('login')
@Throttle({ default: { limit: 5, ttl: 60_000 } })    // 5/min — brute force brake
async login(@Body() dto: LoginDto) { ... }
```

> 🧠 Behind a proxy you must tell Throttler the real client IP:
> `app.set('trust proxy', ...)` (Express), else everyone shares the proxy's IP.

---

## 4. Headers, CORS, payload — the rest of the armor

```ts
// main.ts — production-shaped bootstrap
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import helmet from 'helmet';
import compression from 'compression';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create<NestExpressApplication>(AppModule);

  app.use(helmet());                    // 🛡️ security headers (X-Content-Type-Options, CSP, HSTS…)
  app.use(compression());               // gzip responses
  app.enableCors({
    origin: ['https://app.example.com'],   // allowlist — NEVER true in prod
    credentials: true,
  });
  app.useGlobalPipes(new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }));
  app.setGlobalPrefix('api');
  await app.listen(process.env.PORT ?? 3000);
}
```

| Threat | Defense (clicked all in this chapter) |
| ------ | ------------------------------------ |
| Brute force / DDoS   | ThrottlerGuard + global limits + logins 5/min |
| XSS / clickjacking     | `helmet()` CSP, `X-Frame-Options` |
| CSRF (cookie sessions) | SameSite=Lax/Strict cookies + CSRF tokens (only if you switch to cookies) |
| Body bombs              | Express `json({ limit: '1mb' })` — default 100kb, decide explicitly |
| Enumeration             | Uniform auth error messages (§ 2.2) |
| Token leakage            | Short TTL access (15m), secure storage, HTTPS only |
| SQL injection           | Parameterized queries (TypeORM/Prisma handle) — never string-concat SQL |
| Secrets in repo         | ConfigModule + env, `git-secrets`/gitleaks in CI |

---

## 5. Refresh tokens (the production upgrade)

Access tokens too short to live long; refresh tokens rotate:

1. `POST /auth/refresh` with cookie/body `refreshToken` (long expiry, 30d).
2. Server stores a **hash** of refresh tokens in DB (one row per device),
   rotates it on every use (old token invalidated) → stolen tokens die quickly.
3. Revocation via "logout" (deletes rows) and "forced re-login" lists works.
4. On refresh, validate hash + compare, then issue new access.

Trade-off: DB hit per refresh — worth it for ambient safety; your choice when
you scale ("refresh = stateless but revocable-by-blacklist" is the alternative).

---

## 6. Secrets & config — the auth twin

- `JWT_SECRET` must be ≥ 32 random bytes (e.g. `openssl rand -base64 48`) — never
  default secrets, never commits.
- Different secret per environment; rotate with zero downtime (`JwtModule`
  accepts `secretOrPrivateKey` arrays for overlap periods).
- Hash-verify `argon2.verify` on every request? **No** — verify only at login;
  JWT signature check is the per-request gate.

---

> 🔧 **Hands-on**: have the todo app from 02–04. Add:
> 1. AuthModule above (users table w/ `email` + `passwordHash`).
> 2. `@Public()` on `POST /auth/login`; global `JwtAuthGuard`.
> 3. `GET /me` → `@CurrentUser()` (03 §7). Verify with curl:
>    `curl -X POST localhost:3000/api/auth/login -H 'content-type: application/json' -d '{"email":"a@b.c","password":"x"}'` → token; then
>    `curl localhost:3000/api/me -H "authorization: Bearer $TOKEN"` → 200.
> 4. Watch `/api/todos` without token → 401. With token → works.

---

*Next: [06-nestjs-testing-and-observability.md](06-nestjs-testing-and-observability.md) — tests that survive and logs that operators love.*