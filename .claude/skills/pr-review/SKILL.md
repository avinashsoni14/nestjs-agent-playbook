---
name: pr-review
description: Review-readiness checklist built from what PR reviewers on a NestJS + MongoDB financial backend repeatedly flag, layered on top of the standard code-review and security-review skills. Use before handing off any feature/bug-fix diff, before opening or updating a PR, when writing a PR description, or when asked to review a PR or branch.
---

# PR review

These are the questions reviewers (and static-analysis bots such as Semgrep) consistently raise. A diff is ready only
when a reviewer would approve it **without** leaving any of these comments. The coding rules themselves live in
`AGENTS.md`; this skill is how you check a diff against them the way a reviewer does.

## How to run it

A review has three layers. Run all three on the same diff; this skill does not replace the standard ones.

1. **Standard review skills** (when available in your tool):
   - `code-review` — correctness bugs, reuse/simplification/efficiency. Run it on the branch or PR
     (in Claude Code: `/code-review`, or `/code-review <PR#>`).
   - `security-review` — run it whenever the diff touches controllers/endpoints, guards/auth, DTO validation,
     file uploads, external calls, secrets/config, crypto, PII or DB queries built from input.
   If these skills aren't available, apply the **Standard review baseline** below yourself.
2. **Standard review baseline** (below) — the general questions any good reviewer asks.
3. **Team questions 1–19** (below) — what this team's reviewers specifically flag.

Merge the results into one list: drop duplicates, keep the most specific wording, and verify each finding against
the code before reporting or fixing it (a standard skill can be wrong about this repo's conventions — AGENTS.md wins).

**Self-review (your own change, before hand-off or PR):**
1. Get the diff: `git diff origin/<main-branch>...HEAD` (plus `git diff` for uncommitted work).
2. Run the three layers above. Fix what fails; don't just note it.
3. `grep -rn` every symbol you added, renamed or changed: it has callers, and every caller is updated.
4. Run the verification in AGENTS.md §11. Make sure new spec files type-check (`npx tsc --noEmit`), not just pass
   under a transpile-only test runner.
5. Write the PR description (section at the end).

**Reviewing someone else's PR:**
1. `gh pr view <n>` and `gh pr diff <n>`; read the linked spec/design doc and any companion PR in other services.
2. Read surrounding code for each hunk, not just the diff: callers, schema, existing helpers.
3. Run the three layers above. Only report problems you can point to in the code.
4. Report findings most-severe first, each with `path:line`, the problem, the concrete failure scenario and the fix.
   Label severity: **Blocker** (money, state, data loss, security, contract break, crash), **Major** (bug in an edge
   case, missing test for financial logic, perf issue), **Nit** (naming, style, cleanup). Don't post comments to
   GitHub unless asked.

## Standard review baseline

- **Intent:** does the change do what the ticket/spec asks — no more, no less? Is it the simplest design that works?
- **Correctness:** logic errors, off-by-one, wrong conditions, unhandled branches/errors, async mistakes, regressions
  for existing callers.
- **Design:** right layer and module, clear responsibilities, no new coupling or circular deps, fits existing patterns.
- **Complexity:** could a teammate understand it quickly? No speculative generality or premature abstraction.
- **Tests:** meaningful, deterministic, cover the new behaviour and failure modes, would fail if the code broke.
- **Naming & comments:** clear names; comments explain *why*, not *what*.
- **Security:** input validation, authn/authz, injection, secrets, sensitive-data exposure.
- **Performance & reliability:** query/IO cost, unbounded work, timeouts, retries, idempotency, resource cleanup.
- **Operability:** logs/metrics/alerts to detect failure, safe rollout and rollback, backward compatibility.
- **Every line:** read every changed line, including tests, config and generated-looking code.

## Team questions

**1. "Do we need this?" — the most frequent comment**
- Every new line, param, DTO field, schema prop, interface key, import, `| null`, `?.`, `await` and comment must
  earn its place. Remove: unused params/DTO fields, methods with no caller, `console.*`, unused imports, comments that
  restate the code, truncated/stale comments, commented-out code, redundant `.lean()` (when a schema plugin already
  applies it), redundant `await`, optional chaining on values that are always present.
- Don't add fields "for later". Don't add a fallback the old code didn't have without saying why.

**2. "Is this in scope for this PR?"**
- One concern per PR. Schema changes and the code that depends on a migrated field go in separate PRs; docs,
  dependency bumps, unrelated refactors and renames go elsewhere.

**3. "What happens on the unhappy path?"**
- `undefined`/`null`/empty arrays, documents created **before** a field existed (optional on old data),
  and `0` being falsy (`config.maxAmount ? ... : ...` silently treats a 0 cap as "no cap" — use `!= null`).
- Multiple matches where you expect one → throw, don't silently take `[0]`; filter by status instead of "first element".
- Batch loops: the last partial batch is flushed exactly once.
- `ObjectId` vs `string` comparison (`String(a) === b`), cached values coming back as ISO strings not `Date`,
  TTL units (seconds vs minutes vs ms), date boundaries (`startOfDay`/`endOfDay` in the business timezone).
- If a param is optional but you throw when it's missing, make it **required** so TypeScript enforces it.

**4. "Can this run twice, or at the same time?"**
- Crons, admin/backfill endpoints, webhooks, queue processors and event handlers must be idempotent — a re-run must
  not double-shift dates, double-charge, or re-emit events to partners.
- A lock must cover the read **and** the writes it protects (no check-then-act after releasing the lock).
- Sequence numbers (instalment numbers, counters) must not collide under concurrency.

**5. "In what order do side effects happen?"**
- Validate everything **before** the first write (DB, downstream service, vendor). A throw after a partial write
  leaves users blocked.
- When writing to another service and the local DB, decide the order deliberately and handle failure of the second
  write (compensate, retry, or reconcile) — say which in the PR.
- Per-item failures in a batch/cron: catch, log + alert, continue with the rest; never silently swallow, never let
  one item kill the batch unless that's intended.
- Fire-and-forget (`(async () => {...})()`, un-awaited promises in controllers) is rejected — await it, queue it, or
  attach `.catch` with logging.

**6. "Is the money exactly right?"** — almost always blocking
- The rounding helper on every arithmetic step, `reduce` sum and comparison. Round to whole units only where the
  domain explicitly wants it.
- Include every component: late charges, taxes on fees, fee deductions. If you exclude one, say why.
- What the user is **shown** must equal what is **charged/credited** (same rounding on both paths).

**7. "Does this match the spec and the other services?"**
- Implement what the spec/design doc specifies (URL formats, eligibility states, field names). If you deviate,
  call it out.
- Enums, status values and payload field names shared with other services must match the companion PR exactly.
  Link the companion PR. Check for downstream consumers (apps, other services, API clients) before changing a
  response shape; keep it backward compatible.
- Don't send data to other services that they shouldn't hold (e.g. sensitive identity identifiers).

**8. "Did you reuse what already exists?"**
- Search before writing. Common misses: array/file/rule-engine helpers, existing guards and guard composition, the
  feature-flag helper, shared validation-result types, existing DAO/service methods, a read-only DAO instead of
  `forwardRef` to a service.
- Logic duplicated in 2+ places → one helper/util with a test.

**9. "Is the DAO method generic and efficient?"**
- One parameterised method (`statuses: X[]`, `fields to update`) beats a new method per status/field.
- Projections on every read; include indexed fields in the filter (e.g. pass `userId`); new query shapes need an
  index (declared in the schema, with the winning plan in the PR); non-critical reads on `SECONDARY_PREFERRED`.
- No DB calls inside loops (N+1); chunk large `updateMany`/`bulkWrite` on `$in` lists; `partialFilterExpression` does
  not support `$in`. When updating a field, update its companion fields too (e.g. a pointer field + its change log,
  status + status log).

**10. "Why not pass it from the caller?"**
- Don't re-fetch what the caller already loaded; pass it down. Pass only what is needed (`userId`, not the whole user).
- Pass `onDate` from the top; no `new Date()` / `Date.now()` inside DAOs, utils or deep business logic.

**11. "Throw, or degrade gracefully?"** — make the decision explicit
- Live/money paths: **fail hard**, no silent fallbacks.
- Shadow, analytics, comms and other non-critical paths: catch, log + `Sentry.captureException` with context, continue.
- Client-facing reads (screens, banners): return `null`/default UI rather than a 400/500 for "nothing to show".
- Use the project error class with the correct HTTP status — not `new Error()`, not a blanket `BAD_REQUEST` in a
  catch, not a 500 for user input problems. Malformed tokens → 401, not 500.

**12. "Does the name say what it does?"**
- Name by behaviour, not by inputs. If a function does more than its name says, split it.
- Reuse the domain's existing terms, camelCase locals and keys (except raw vendor payloads), no `data`/`temp`/`a`,
  no redundant class context in method names, distinct names for distinct concepts (`syncStatus` vs `status`).

**13. "Can this be simpler?"**
- Early returns instead of nested `if`s; `switch` over long `if/else` chains on an enum; name complex conditions as
  `const`s; private methods instead of self-invoking functions; avoid `!` non-null assertions; don't make sync code
  `async` just to read a flag; no `Promise.all` wrapper around non-async mapping.

**14. "Are the types honest?"**
- No `any`, no `as unknown as X` to force a mismatched shape, no `Promise<any>` on endpoints. Use `Pick`/`Omit` of the
  schema instead of retyping keys; reuse the DTO/interface instead of a near-duplicate; schema `@Prop` type matches
  the TS type (`_id: string` ≠ `new Types.ObjectId()`).

**15. "Where are the tests, and do they prove it?"**
- Reviewers block financial/eligibility logic with zero tests. Tests must type-check, reach the branch they claim
  to test, assert exact values (`toBe(239)`, not `toBeLessThan(480)`), and never delete existing non-flag tests.

**16. "Will we know when it breaks in prod?"**
- Log early returns/skips and decisions for post-live monitoring, with correct context keys. Alert on unexpected
  vendor non-2xx and unexpected states. Audit log for security-relevant actions (token issuance, admin changes).

**17. "Is the config and rollout ready?"**
- A new config key must exist in **every environment's config before deploy** — `getOrThrow` crashes boot
  otherwise; `get(...) ?? default` silently pins the default forever. List every new key + value per env in the PR.
- New flags default off; flag-off path is byte-for-byte the old behaviour. New crons need the scheduler updated too.
  Infra you depend on (functions, gateways, batch executors) must be live first.

**18. Security (reviewers + static-analysis blocking rules)**
- Never build Mongo filters/updates directly from request bodies (NoSQL injection) — map validated DTO fields
  explicitly. No `obj[userInput]` bracket access. No `new RegExp(userInput)` (ReDoS) — escape or avoid.
- No user-supplied storage keys/paths — whitelist via enum. Validate uploads (mime + content), rate-limit upload
  endpoints.
- No hard-coded credentials, no secrets in URLs/query strings, no deprecated `crypto.createCipher`. Token-minting /
  state-changing endpoints are `POST`/`PATCH`, never `GET`. Every new endpoint has guards + authorization metadata.

**19. Nits that still get posted (and are free to avoid)**
- Prettier/eslint formatting, trailing whitespace, double blank lines, unused imports, typos, magic numbers
  without a named constant, `!== undefined && !== null` instead of `!= null`, `Object.values(Enum)` in schema `enum`.

## PR description

Fill `pull_request_template.md` and include:
- **What & why** + ticket / spec / design-doc links; any deliberate deviation from the spec.
- **Companion PRs** (other services, apps) and contract changes; backward-compatibility notes.
- **Rollout:** feature flags (default state), new config keys per environment, cron/scheduler changes, infra that
  must be live first, and how to roll back.
- **DB impact:** new queries/indexes with winning plans, schema changes, backfills.
- **Risk & idempotency:** what happens on retry/concurrent calls and on partial failure.
- **Tests:** what was added and the command/output proving it passes.
