# Web-service skeleton conventions

Rules are tiered MUST / SHOULD;
numbers are inspection triggers only, never hard rules. Scope is web
services; the web-game skeleton (scenes/entities/systems/core/services)
is unchanged, and the banned-name list here does not rename game core/.

## Skeleton A: static content site + tiny API

```
site/
  README.md  AGENTS.md  .env.example
  docs/spec.md            # invariants (privacy, content rules)
  public/                 # fixed-name: robots.txt, favicon, og image
  src/
    pages/                # thin shells (or plain .html at root, stage 0)
    features/<domain>/    # components + pure logic + tests colocated
    styles/               # tokens + global
  functions/
    api/<endpoint>.js     # thin: validate whitelist -> domain -> response
    _middleware.js        # request id, headers (only if needed)
  tests/e2e/
  tools/                  # content generation, verification scripts
```

Pure calculation logic lives inside its feature folder, named after the
domain (for example features/chart/aspects.ts), not in a core/ folder.

## Skeleton B: backend service with DB + auth + jobs

```
service/
  README.md  AGENTS.md  .env.example
  docs/spec.md  docs/decisions/
  src/
    main.<ext>            # wiring only: config, routes, jobs assembled here
    config/               # env read + validate, fail fast; imports nothing
    auth/                 # authentication only; identity types exit here
    http/                 # error format, request id, rate limit
    features/<domain>/    # one file first; routes, schema, domain, data, test
    payments/             # capability-named adapter: checkout, webhook
    email/                # capability-named adapter, when it exists
    jobs/                 # thin triggers -> same domain functions
  db/migrations/          # numbered, append-only once applied
  tests/e2e/
  tools/                  # admin one-offs, seed, backup
```

Import direction: config <- auth <- http; none of the three imports a
feature; features take identity types only from auth/'s exit; routes are
assembled in main. External-service adapters are named after the
capability (payments/, email/), never adapters/ or common/.


## MUST

- Change locality decides structure disputes: when structure is
  contested, count how many places a typical change must touch.
- Import direction is written separately from call order. Handlers may
  import domain and adapters; domain imports no HTTP, database,
  framework, or SDK; adapters import at most domain types. Enforce by
  lint where possible.
- Queries and transactions stay in the shell. Domain code receives a
  snapshot and returns a decision; it never queries or opens a
  transaction.
- Boundary processing order is fixed: authentication, then schema
  validation with resource limits (payload size, array length,
  pagination cap), then load the resource, then authorization, then
  semantic checks in domain pure functions. Applies to HTTP input,
  webhooks, and external responses. Authorization is a step in this
  order, not a validation layer.
- Access control is default-deny allowlist at three layers: function
  (may this role do this operation, including method swaps), resource
  (is this record theirs), field (input and output allowlists only).
  Never serialize database rows directly.
- Secrets come from environment variables only. .env is never
  committed; no secret appears in a frontend build. A PUBLIC_ prefix
  is a naming convention, not a security boundary.
- One error format for the whole project, converted at the boundary
  (http layer or portal layer). Building an http/ module just for this
  is not required.
- Jobs and webhook handlers are idempotent: idempotency key, unique
  constraint, or event-id deduplication, not merely "safe to rerun".
- Concurrent writes that guard a business invariant use conditional
  update or a database constraint.
- SDK imports appear only in capability-named adapter modules (for
  example payments/checkout.ts). SDK types never leak into domain or
  feature function signatures.
- Authorization lives in feature pure functions; middleware does
  authentication only.
- Banned folder and package names in web services: common, shared,
  utils, helpers, misc, core, lib. Use named modules instead (http/,
  auth/, config/), with direction config <- auth <- http, and routes
  assembled in main so http/ never imports features.
- Evolution triggers are state, auth, payments, webhooks, and durable
  background work appearing — never endpoint count. The auth trigger
  is a privileged operation or protected identity (admin publishing,
  private preview, expensive generation, non-public personal data),
  not the existence of user-owned rows.
- Every anonymous operation is listed explicitly and carries abuse
  limits: rate limit, quota, expensive-operation cap.
- Side effects that must survive failure, retry, or client disconnect
  (for example an order confirmation email) are never fire-and-forget
  inside the request. When a database write must reliably trigger an
  external effect, use a transactional outbox.
- Every kind of state names its source of truth. Payment status is
  provider-authoritative; the local copy is reconciled by webhook.
  Rebuildable derived data (for example generated pages) is marked
  rebuildable and is not rescued by backups.
- Once state exists, recovery procedures exist: backup with at least
  one real restore drill, job retry cap with dead-letter, webhook
  replay, and a personal-data deletion flow including when backup
  copies expire.
- After an evolution trigger appears, tests are mandatory: unit tests
  for domain pure functions, integration tests for shell flows.
  Without those tests, YAGNI is not a reason to skip a boundary.

## SHOULD

- One deployable per product. Split only with concrete evidence:
  scaling (different instance counts or resource specs), cadence (one
  part must ship on a schedule the other cannot follow), isolation
  (failure or keys must not share a runtime), or runtime mismatch.
- Workspace/monorepo only with two or more deployables sharing
  must-sync code. Shared packages are content-named
  (packages/api-contract, packages/design-tokens), never
  packages/shared.
- Multiple entry points live inside one deployable first, like Go's
  cmd/.
- Feature folders when a business capability coheres (qualitative
  trigger, no numeric count). Cross-feature access goes through named
  modules and explicit exits; feature code takes identity types only
  from auth/'s exit.
- A module starts as one file. Split when testable pure rules appear
  or around the 300-line inspection trigger.
- No speculative abstractions. An interface is built only when a
  second real implementation exists or is scheduled, or when a fake
  is needed to stably reproduce partial success/failure that
  integration tests cannot reproduce.
- Payment order: write the pending order and idempotency key first,
  then charge, then reconcile by webhook.
- Staged snapshot: the shell queries once, a pure function decides
  what to query next, then query again.
- Duplicated queries are extracted only at the second synchronized
  change in different PRs, into the semantic owner; other modules
  import through the owner's exit.
- Before any evolution trigger: unit tests for pure rules,
  integration tests optional.
- Named exports only, tests beside the file they test, folder nesting
  at most three to four levels.
- CODEOWNERS when there are two or more collaborators; not required
  for a solo project.
- "HTTP cannot finish in time" decides async or not; it does not
  decide durable or not. Durability is decided by whether the work
  must still complete after failure.
- Durable work starts as a jobs table plus a scheduled worker, as
  another entry point of the same deployable. Move to a managed queue
  only when polling load or latency proves insufficient.
- Rebuildable work (for example regenerating static pages) runs as a
  scheduled build, not through the job queue.

## NOT-do

- Monorepo or apps/ + packages/ as the default.
- Fixed controller/service/repository trio per module.
- Repository interface for a hypothetical database swap.
- Queries or transactions inside domain code.
- SDK types in domain or feature signatures.
- Extracting shared code because of occurrence count.
- Authorization in global middleware, or written as a validation
  layer.
- Serializing database rows as responses.
- Endpoint count as a split or evolution reason.
- CORS treated as authorization.
- Denylist input filtering.
- Local payment status overriding the provider on mismatch.

## Open items

- Compensation-flow testing, fake versus fault injection: cost
  question only. Revisit at the first compensation flow; write both,
  compare cost.
- Stack choice is deliberately not prescribed: decide per project
  (static-first plus separate API versus one standard stack; embedded
  database versus Postgres from day one; sensitive user data local-only
  versus server-stored after login) and record the decision in
  `docs/decisions/`.
