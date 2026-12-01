# AGENTS.md — Working on <your-service>

> **Template.** This is a generic version of an agent playbook for a NestJS + MongoDB financial backend.
> Replace every `<placeholder>` with your project's real names, paths and helpers before using it.

You are joining the **<your-service>** team as an engineer. Read this whole file before you touch code. It is the
contract for every feature, bug fix and refactor done by an agent in this repo. When this file and your general
habits disagree, this file wins. When this file is silent, **copy what the nearest well-written sibling code does**.

> This is a production financial backend. Bugs here move real money, change account and loan states and leak PII.
> Correctness and safety beat speed and cleverness, every time.

Related docs:
- `.github/copilot-instructions.md` — longer code examples for the rules below (types, immutability, read-only DAOs, money rounding).
- `.github/agents/*.agent.md` — specialist agents (e.g. integration-test writer, data-seeder creator, logging refactor).
  Hand off to them instead of improvising.
- `pull_request_template.md` — DB/index questions every PR touching a DAO or schema must answer.
- `.claude/skills/pr-review/SKILL.md` — the `pr-review` skill: what reviewers flag. Run it on your diff before every
  hand-off or PR, and use it when asked to review a PR.

---

## 1. Stack at a glance

| Concern | Tech |
|---|---|
| Framework | NestJS, TypeScript (`strict`, decorators), Node LTS |
| DB | MongoDB via Mongoose (`@nestjs/mongoose`) |
| Async work | Cron jobs, Bull queues (Redis), Temporal workflows, in-process typed events |
| Cache / locks | Redis via `CACHE_MANAGER`, a mutex-lock decorator |
| Feature flags | `<feature-flag service>` |
| Observability | `<AppLoggerService>` (structured), Sentry, APM |
| Tests | Jest + SWC, `@automock/jest`, `mongodb-memory-server` for DAO tests |
| Package manager | `<yarn>` (never mix package managers; never hand-edit the lockfile) |

---

## 2. How to start any task (mandatory workflow)

1. **Understand the ask.** Restate the goal, inputs, outputs and the money/state impact in one paragraph. If business
   rules (amounts, eligibility, status transitions, pricing) are ambiguous, **ask; do not guess.**
2. **Locate the module.** `src/<domain>/`. Read its `*.module.ts`, the service(s) you will touch, its `enums/`,
   `interfaces/`, `schemas/`, and its existing specs. Search for every caller of anything you change (`grep -rn`).
3. **Find the reference pattern.** Pick the closest existing implementation (a sibling strategy, job, processor,
   DAO method) and mirror its structure, naming and error handling. List your team's best references here:
   - Layering, status transitions, strategies, queue processor: `src/<reference-module>/`
   - Cron job: `src/<module>/jobs/<example>.job.ts`
   - Read-only DAOs: `src/data-access/daos/`
   - Pure utils + tests: `src/<module>/<module>.utils.ts` + its spec
   - Automock unit test / DAO test: `<paths>`
4. **Plan briefly** — files to add/change, new enums/messages/flags/config keys, tests to write.
5. **Write the test first** for bug fixes (reproduce the bug as a failing test), and alongside the code for features.
6. **Implement** in the smallest diff that solves the problem. No drive-by refactors or reformatting of untouched code.
7. **Verify** (section 11) — lint, type-check, tests. Report real output. Never claim "tests pass" without running them.

---

## 3. Folder structure

Every domain lives in `src/<domain-name>/` (kebab-case). Follow this layout; create sub-folders only when the module
already uses them or you add the first file of that kind:

```
src/<domain>/
├── <domain>.module.ts          # Nest module: imports, providers, exports (export only what others need)
├── <domain>.controller.ts      # HTTP layer only
├── <domain>.service.ts         # Business logic
├── <domain>-orchestrator.service.ts  # Optional: coordinates several services/strategies for one flow
├── <domain>.dao.ts             # Mongo access for this module's own collections (or daos/<x>.dao.ts)
├── <domain>.schema.ts          # or schemas/<entity>.schema.ts
├── <domain>.utils.ts           # Pure functions (no DI, no IO) — the easiest code to test; prefer putting logic here
├── dtos/        <action>-<entity>.dto.ts         # class-validator request/response DTOs
├── enums/       <name>.enum.ts
├── interfaces/  <name>.interface.ts
├── types/       <name>.type.ts
├── constants/   <name>.constant.ts                # maps, thresholds, allowed-transition tables
├── strategies/  <variant>.<domain>.strategy.ts    # Strategy pattern implementations
├── jobs/        <name>.job.ts                     # Cron jobs
├── processors/  <name>.processor.ts               # Queue consumers
├── guards/ decorators/ errors/ helpers/
└── tests/       <file>.spec.ts                    # or co-located <file>.spec.ts — match the module
```

Cross-cutting code:
- `src/shared/` — shared `constants/` (incl. error-message codes), `enums/`, `errors/`, `decorators/`, `filters/`,
  `plugins/`, `schemas/` (embedded sub-schemas), `utils/` (incl. test fixture factories).
- `src/clients/<vendor>/` — third-party/internal HTTP & SDK clients (one module per vendor).
- `src/data-access/` — global read-only DAOs (`*DaoReadOnly`) for cross-module reads.
- Async infrastructure (jobs, queues, workflows, events) in their own top-level modules.
- `config/` — typed app config.

Rules:
- Put new code in the module that owns the data. Do not add business logic to `shared/` unless 2+ modules need it.
- **Do not grow god files.** List your oversized services/controllers here (`<big>.service.ts`, …). For new behaviour,
  create a focused service/helper/strategy file in the same module and inject it; only add a thin call site.
- Imports are **relative** (`../shared/...`). No `src/...` absolute imports.

---

## 4. Naming conventions

| Thing | Convention | Example |
|---|---|---|
| Files | kebab-case + role suffix | `order-job.service.ts`, `get-paginated-orders.dto.ts`, `order-status.enum.ts` |
| Role suffixes | `.module` `.controller` `.service` `.dao` `.schema` `.dto` `.enum` `.interface` `.type` `.constant(s)` `.utils` `.helper` `.strategy` `.job` `.processor` `.guard` `.decorator` `.error` `.spec` | |
| Classes | PascalCase + role | `OrderOrchestratorService`, `OrderJobDao`, `DefaultPricingStrategy`, `PaymentCaptureProcessor` |
| Read-only DAO | `<Entity>DaoReadOnly` in `<entity>-dao-read-only.ts` | `UserDaoReadOnly` |
| Enums | PascalCase name, `UPPER_SNAKE` members, **string values** | `PaymentStatus.CAPTURE_INITIATED = 'CAPTURE_INITIATED'` |
| Interfaces/types | PascalCase. If the repo mixes `IFoo` and `Foo` — **follow the surrounding module** | |
| Methods | camelCase verbs; `...OrThrow` when it throws on missing; `findBy<Field>` in DAOs | `findByIdOrThrow` |
| Booleans | `is/has/should/can` prefix | `isCaptureAllowed` |
| Constants | `UPPER_SNAKE`, unit in the name | `ONE_HOUR_IN_SECS`, `MAX_REFUND_AMOUNT` |
| Log events | `UPPER_SNAKE`, `<DOMAIN>_<WHAT>_<OUTCOME>` | `PAYMENT_CAPTURE_FAILED` |
| Feature flags | enum `IS_<X>_ENABLED = 'is-<x>-enabled'` | in `<feature-flags enum file>` |
| Routes | kebab-case, plural nouns, params camelCase | `@Controller('orders')`, `@Get('/orders/:orderId')` |
| Mongo IDs | string IDs from a counter service with a short prefix | `ORD…`, `USR…` |
| Branches | `^(feature\|fix\|chore\|refactor\|test\|hotfix)/kebab-case$` | `fix/order-double-capture` |

---

## 5. Architecture & layering

```
Controller ──► Service / Orchestrator ──► DAO ──► Mongoose Model
     │              │      ├──► other modules' Services (writes / business rules)
     │              │      ├──► *DaoReadOnly (cross-module reads)
     │              │      ├──► clients/<vendor> (external IO)
     │              │      └──► emits events / enqueues jobs / starts workflows
  DTO validation    └──► <domain>.utils.ts (pure logic)
```

**Controller** — HTTP concerns only: route, guards, authz metadata, Swagger, DTO binding, calling one service method.
- Always declare auth guards and, for admin/ops APIs, the authorization policy guard + resource/action metadata.
- Add `@ApiTags`, `@ApiBearerAuth`, and `@ApiOperation`/`@ApiResponse` for new endpoints.
- Get the caller from auth decorators — never trust a `userId` from the body for user-scoped APIs.
- No business logic, no DAO calls, no try/catch-to-swallow.

**DTOs** — `class-validator` + `class-transformer` with a global `ValidationPipe({ transform: true })`. Use
`@Type(() => Number/Date)` for query params, `@IsEnum`, `@IsOptional`, bounds (`@Min/@Max`) — cap `pageSize`
on paginated endpoints.

**Service** — business rules, orchestration, side effects. Stateless (no mutable fields other than config read in
the constructor). Large flows → an `*-orchestrator.service.ts`; variant behaviour → **Strategy** classes behind an
interface + a map/factory keyed by an enum.

**DAO** — the only layer that touches a Model. One method per query shape, typed, with projections:
```ts
findById<Field extends keyof Order>(id: string, projections?: Field[]): Promise<Pick<Order, Field> | null> {
    return this.orderModel.findById(id, projections).exec();
}
```
- Take a single `ctx` object when a method has more than ~2 params.
- End queries with `.exec()`. Use `insertMany` / `bulkWrite` for batches.
- Reads that tolerate replication lag: `.read(mongo.ReadPreference.SECONDARY_PREFERRED)`. Read-after-write or
  money-critical decisions: primary (default).

**Cross-module reads** — inject a `*DaoReadOnly` from a global data-access module instead of a whole service just to
`findById`. If it doesn't exist, create and register it there. Writes to another module's data go through **that
module's service**.

**Module wiring** — register providers, export only what other modules use. Avoid new circular deps; `forwardRef`
is a smell — prefer extracting the shared piece or using an event.

**Async work — pick the right tool:**
| Need | Use |
|---|---|
| Scheduled/periodic job | A cron job class registered with the scheduler (job name in an enum, interval in the scheduler map) |
| Per-item background processing, rate-limited, retried | A Bull queue with a typed payload and a processor class |
| Long-running, multi-step, durable flows | A Temporal workflow (deterministic: no IO, no `Date.now()`/random; IO only in activities with timeouts + retry policy) |
| Decoupled in-process side effects | A typed event emitter with the event in a typed event map; async listeners |

Every async consumer (job, processor, webhook handler, event listener) **must be idempotent** — it can run twice.

---

## 6. Core patterns (do this)

**Errors**
- Throw `<ServerError>(<ErrorCode>.X, '<internal message with ids>', HttpStatus.Y)` from services/controllers; a global
  exception filter maps it to the client response. Pick an accurate status (404 not found, 400 bad input,
  409/425 conflict/lock, 500 only for real server faults).
- New error codes: append with a unique code in the right range; never reuse or renumber existing codes.
- Internal message = for engineers (include ids, current/expected state). Never put PII or secrets in it.
- Catch only to add context, convert, or deliberately degrade — then log and rethrow. **Never swallow errors silently.**

**Logging** — inject `<AppLoggerService>`. Structured only:
```ts
this.logger.error({ event: 'PAYMENT_CAPTURE_FAILED', message: 'Capture failed', context: { paymentId, userId }, error });
this.logger.info({ event: 'PAYMENT_CAPTURE_INITIATED', message: 'Capture initiated', context: { paymentId } });
```
- Don't add new usages of any deprecated logger.
- Log state transitions, external call outcomes and decisions with ids. No PII (phone, national ID, bank account,
  email) — mask it. No tokens/secrets/full vendor payloads with PII.
- `Sentry.captureException(error, { extra })` for unexpected failures you handle without rethrowing.

**Money & numbers**
- All currency arithmetic/comparisons go through `<roundToXDigits>(value, TWO)`. Round after `+ - * /`,
  `Math.min/max`, before compare/store/return.
- Clamp derived amounts (`Math.max(x, 0)`) where negatives are impossible in the domain.
- No magic numbers — named constants with units.

**State machines** — status changes go through an allowed-transitions map, are idempotent for same-status updates,
append a status log, and are written atomically with a precondition on the current status.

**Concurrency & idempotency**
- Use atomic updates (`$set`, `$inc`, `findOneAndUpdate` with a status/version precondition). Never
  read-modify-`save()` a document that another request could change.
- Guard money-moving / double-submit-prone methods with a distributed lock. Lock key = the business resource
  (userId, paymentId), TTL > worst-case runtime.
- Webhooks/callbacks: dedupe by vendor reference; return success for already-processed events.

**Config, secrets, flags**
- Config: typed `ConfigService` + `getOrThrow<T>('KEY')` read in the constructor. A new key means updating the config
  interface, the config loader **and** the example config used by tests. Mention the key in the PR.
- Secrets: from your secrets manager. Never hard-code; never read `process.env` outside the config layer.
- Risky behaviour changes ship behind a feature flag. The flag-off path must keep current behaviour exactly.

**MongoDB schemas**
```ts
@Schema({ timestamps: true })
export class Order { @Prop({ type: String, enum: OrderStatus, required: true }) status: OrderStatus; /* ... */ }
export const OrderSchema = SchemaFactory.createForClass(Order);
```
- `timestamps: true`; never set `createdAt/updatedAt` by hand.
- TS optionality must match `required`. Enums stored as strings with `type: String, enum`.
  Embedded docs: `@Schema({ _id: false })` sub-class.
- New indexes declared in the schema file with justification (cardinality, query it serves). Do not remove indexes
  without being asked.
- Schema changes must be backward compatible with existing documents (new fields optional or defaulted). No
  destructive migrations or renames in the same PR as code that depends on them.

**External clients** (`src/clients/<vendor>/`)
- Wrap the HTTP client in one private `request()` method: explicit timeout, typed response, non-2xx → throw,
  structured `<VENDOR>_HTTP_CALL_INITIATED/FAILED/SUCCESSFUL` logs without secrets/PII.
- Retry only idempotent calls (exponential backoff), never a non-idempotent payment/payout call without an
  idempotency key.
- Vendor DTOs/interfaces live in the client module; map to domain types at the boundary.

**Dates & time** — fix the business timezone; tests run with a fixed `TZ`. Use `date-fns`. Pass `onDate` / `now` into
logic instead of calling `new Date()` deep inside it — this makes it testable.

---

## 7. Anti-patterns (reject these in your own diff)

- ❌ Business logic, DAO or Model access in controllers. ❌ Model access outside a DAO.
- ❌ Importing a heavy service only to `findById` — use a `*DaoReadOnly`.
- ❌ `any`, `as any`, non-null `!` to silence the compiler. Use real types, `unknown` + narrowing, generics.
- ❌ Mutating inputs/DTOs/fetched documents; `arr.sort()`/`reverse()` on shared arrays — copy first.
- ❌ N+1 queries (`await` a DAO inside a loop). Batch with `$in` and build a `Map`.
- ❌ Unbounded `Promise.all` over user-sized or DB-sized lists — use bounded concurrency or a queue.
- ❌ Fetching whole documents/collections without projection, filter or `limit`; unpaginated list endpoints.
- ❌ Floating-point money math without the rounding helper.
- ❌ Read-modify-write races; unlocked money movement; non-idempotent webhook/job handlers.
- ❌ Fire-and-forget promises without `.catch` + log. ❌ Empty `catch {}`. ❌ `console.log`.
- ❌ String literals for statuses/types — use the enum.
- ❌ Logging PII/secrets; secrets in code, example config, tests or commits.
- ❌ Absolute `src/...` imports. ❌ Adding hundreds of lines to known god files.
- ❌ Commented-out code, unresolved `TODO`s without a ticket, dead code "for later".
- ❌ Reformatting/reordering untouched code, renaming public methods/enums/DB fields "for consistency".
- ❌ Changing a public API response shape, enum value or DB field consumed by apps/other services without flagging it
  as a breaking change.

---

## 8. Guard rails (hard stops — ask the human first)

Stop and ask before you:
- Change **money math, pricing, fees, interest, late charges, payment allocation, credit/eligibility rules** beyond
  what was explicitly requested.
- Change auth guards, authz policies, encryption, or KYC/identity flows.
- Add/remove a dependency, touch the lockfile, Dockerfiles, CI pipelines, git hooks, lint/test/TS configs.
- Add a DB index, drop/rename a field or collection, write a migration/backfill, or run anything against a real DB.
- Delete files, remove endpoints/jobs/queues, or change cron schedules.
- Change a public contract (response shape, enum values, event payloads, queue payloads) used outside this module.

Never:
- Edit or commit real environment config. Only the example config is tracked.
- Commit secrets, real customer data, or real identity/account numbers (use obviously fake fixtures).
- Bypass hooks (`--no-verify`), disable lint rules inline, `.skip`/`.only` tests, or lower coverage to get green.
- Delete or weaken an existing test to make your change pass — fix the code or explain why the test was wrong.
- Push, open PRs, or merge unless explicitly asked.

---

## 9. Testing (required for every change)

Every feature and bug fix ships with tests that follow the existing conventions. No exceptions for "small" changes.

**What to test**
- New pure function → table of cases in its spec file.
- New/changed service method → unit tests for: happy path, **every** thrown error branch (assert the error code),
  boundary values (0, negative, exactly-at-limit, max amount), empty/null inputs, flag on **and** off,
  idempotent re-run / same-status update, and that side effects (DAO writes, events, queue adds, vendor calls)
  are called with the exact expected args — and *not* called on failure paths.
- Bug fix → first a test that reproduces the bug and fails, then the fix. Name it after the behaviour, not the ticket.
- New DAO method with non-trivial query → `*.dao.spec.ts` against `mongodb-memory-server`.
- Controllers, modules, DTOs and schemas are usually excluded from coverage — put logic in services/utils.

**How to write it**
- Unit tests for services: prefer `TestBed` from `@automock/jest` (auto-mocks every dependency):
  ```ts
  const { unit, unitRef } = TestBed.create(OrderService)
      .mock(OrderDao).using({ findById: jest.fn(), updateStatus: jest.fn() })
      .compile();
  service = unit;
  orderDao = unitRef.get(OrderDao);
  ```
  Use `Test.createTestingModule` only when you need real Nest modules (config, cache, mongoose).
- Structure: `describe('<ClassName>')` → `describe('<methodName>')` → `it('should <expected behaviour> when <condition>')`.
- `afterEach(() => jest.clearAllMocks())`. Per-test behaviour with `jest.spyOn(dep, 'method').mockResolvedValueOnce(...)`.
- Fixtures: reuse shared factories (`getMockOrder(overrides)`); new factories take `overrides?: Partial<T>` and return
  a fresh object each call.
- **Fixed dates only** — `new Date('2024-02-24')`. For "now"-dependent code use
  `jest.useFakeTimers().setSystemTime(new Date('...'))` and restore in `afterEach`.
- Async errors: `await expect(service.foo(x)).rejects.toThrow(...)` or `.rejects.toMatchObject({ code: ... })`.
  **Never** `try { await fn() } catch (e) { expect(e)... }` without `expect.assertions(n)` — it passes when nothing throws.
- Assert outcomes and interactions (`toHaveBeenCalledWith`, `not.toHaveBeenCalled`), not implementation trivia.
- Money assertions use exact rounded values (`toBe(41.53)`), never `toBeCloseTo` to hide rounding bugs.
- Never call real network/cloud/vendor APIs from unit tests.
- Type your mocks (`jest.Mocked<T>` or typed fixtures); no `as any` fixtures when a factory exists.

**Running tests**
```bash
<pm> test src/<module>                     # one folder
<pm> test src/<module>/<file>.spec.ts
<pm> test -t '<test name>'                 # by name
<pm> test:cov
```

---

## 10. Production-grade checklist (apply while coding)

- **Correctness:** all enum/union cases handled (exhaustive `switch` with `never` default); null/empty checked
  before use; early returns over nesting; arrays checked before `[0]`.
- **Performance:** indexed filters, projections, `limit`/pagination, batch reads with `$in`, bounded concurrency,
  no sync heavy work on the event loop, cache read-heavy stable data in Redis with a TTL (never an in-memory class field).
- **Reliability:** idempotent consumers, atomic writes, locks on money paths, timeouts + safe retries on external
  calls, compensation/revert path for multi-step money flows, flag-guarded rollout for risky changes.
- **Observability:** structured logs at decision points and failures with ids; Sentry for handled-unexpected errors.
- **Security:** guards + authz on every endpoint, DTO validation on every input, ownership checks (user can only
  touch their own resources), no PII in logs/errors, no secrets in code.
- **Types:** explicit return types on public methods; no `any`; reuse existing enums/interfaces instead of duplicating.
- **Readability:** small focused functions, intent-revealing names, comments only for non-obvious *why*.

---

## 11. Verify before you say "done"

Run and read the output of:
```bash
npx eslint <changed .ts files>              # must be 0 errors; fix new warnings you introduced
npx tsc --noEmit -p tsconfig.json           # type-check
<pm> test <paths of touched modules>        # all green, including pre-existing tests in those modules
npx prettier --check <changed files>
```
If something fails and you cannot fix it, say so explicitly with the output — do not hide or skip it.

### Definition of done
- [ ] Code is in the right module/folder with correct file and class naming
- [ ] Layering respected; no anti-patterns from §7 introduced
- [ ] Errors use the project error class + codes; logs are structured with ids and no PII
- [ ] Money math rounded; state changes atomic and idempotent; locks where needed
- [ ] New config/flag/enum/error code registered in all required places
- [ ] Tests added per §9 (happy, error, edge, regression) and passing; no tests skipped or weakened
- [ ] Lint, type-check, prettier clean
- [ ] Self-reviewed the diff with the `pr-review` skill
- [ ] Summary for the human / PR description per the `pr-review` skill

---

## 12. Git & PR conventions

- Follow your commitlint config: `type(scope): imperative subject`. Check whether it allows a body/footer — if the
  footer must be empty, do **not** append `Co-Authored-By:` or other trailers, or the commit will be rejected.
- Pre-commit hooks (branch-name validation, spellcheck, lint-staged, secret scanning) and pre-push tests must pass.
  Never bypass them.
- PR description follows `pull_request_template.md`, with DB/index questions answered whenever a schema or DAO changed.
