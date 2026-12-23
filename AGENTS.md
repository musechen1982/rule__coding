# Project structure and coding rules for AI agents

Drop this file into a project root as `AGENTS.md` (or point your agent's
instruction file at it). It is tool-agnostic: no specific agent, editor,
or platform is assumed. Domain skeletons and the git workflow are in
`docs/` beside this file; if you copy only this file, the rules below
still stand on their own.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are used as in
RFC 2119. Numbers (line counts, folder depth, branch lifetime) are
inspection triggers, not hard limits: crossing one means stop and look,
not automatic failure.

## 1. Structure: the criterion

- **Change locality is the quality criterion.** Changing one feature
  should touch only that feature's own block of files. If a typical
  change requires shotgun edits across unrelated folders, the structure
  is wrong regardless of how tidy it looks. Finding files is cheap;
  low coupling is what matters.
- **Dependency direction is explicit.** Core/domain logic never depends
  on UI, rendering, transport, framework, or infrastructure
  implementation. Simulation never depends on rendering. Handlers may
  import domain code and adapters; domain code imports none of them.
  Adapters import at most domain types. Enforce direction with a
  linter where the toolchain allows it.
- **One primary responsibility per file; the filename states the main
  concept.** No `utils/`, `helpers/`, `common/`, `misc/`, or `shared/`
  junk drawers — name modules after their domain (`math/`, `geometry/`,
  `collision.ts`, `payments/`).
- **Anything a tool can enforce is enforced by tool, not prose.**
  Types, formatter, linter, and tests carry the rules they can check;
  this file carries only what tools cannot.

## 2. Repository layout

Root holds project-level things only: `README.md`, `AGENTS.md`,
license/changelog when public, tool configuration, `.gitignore`,
`.env.example`, and a few top folders — `src/`, `public/` (files copied
as-is: favicon, fixed-name assets), `tests/` or `e2e/`, `tools/` or
`scripts/`, `docs/`.

- Build output, dependency directories, caches, and `.env` never enter
  version control. `.env.example` (names only) does.
- `src/` is not universal: follow the language's convention (for
  example Go packages at root with `internal/` and `cmd/`; Python
  src-layout so tests cannot import the uninstalled local copy).
- Monorepo (`apps/` + `packages/`, one lockfile) only when there are
  two or more deployables sharing code that must stay in sync. A single
  site, game, or service does not need it. Shared packages are named
  after their content (`packages/api-contract`), never
  `packages/shared`.
- No empty template directories. A folder appears when real files need
  it.

Three documents, no overlap:

- `README.md` — for humans: what it is, install, run, build.
- `AGENTS.md` — for agents: instructions, boundaries, canonical
  commands. Commands live in exactly one place; other docs point here.
- `docs/spec.md` — invariants: what must stay true (core rules,
  privacy, data ownership). Architecture decisions with lasting
  consequences go in `docs/decisions/` as short records: context,
  options considered, decision, consequences.

## 3. Folders: by feature, not by type

- Start flat. Split into feature folders when files cohere around a
  feature — the same feature's files scattered across three or more
  folders is the signal. Nesting at most three to four levels.
- Colocate implementation, types, feature assets, and fast unit tests
  (`collision.ts` beside `collision.test.ts`). Cross-feature
  integration and end-to-end tests live in `tests/`.
- Conventional names, full English words: `README`, `docs`, `tests`,
  `src`, `assets`, `tools`, `examples`. A folder is named after what it
  contains, never an abbreviation a newcomer must decode.
- Each feature folder has a clear public exit; other code imports
  through it, never into internals. An index file is the usual form,
  not mandatory for tiny features. No indiscriminate barrel
  re-exporting everything.
- Shared code exists only when a second real consumer exists with the
  same semantics and a clear owner. Duplication is cheaper than the
  wrong abstraction; extract at the second synchronized change, into
  the semantic owner.
- Ordinary modules have no implicit import side effects.
  Initialization is explicit and centralized in the entry point, which
  wires things together and contains no business logic.

## 4. Naming

One convention per project; the filename says what is inside.

- Files: `kebab-case` or `snake_case` — pick one per project. Role
  suffixes when useful (`game.scene.ts`, `snake.spec.ts`).
- Classes and types `PascalCase`; variables and functions `camelCase`
  (or the language's idiom); global constants `UPPER_SNAKE_CASE`.
- Folders: lowercase nouns, plural or feature name (`scenes/`,
  `player/`).
- ASCII lowercase filenames; never two files differing only by case
  (some filesystems are case-insensitive, build servers often are
  not).
- Named exports only, no default export (where the language has the
  choice): a wrong import name fails loudly instead of silently
  binding the wrong thing.

## 5. Inside a file: reading order

Code has an order. A reader should meet the purpose first, the main
flow next, and details last.

- Section order: header comment (purpose, interface, invariants —
  proportional to the cost of misunderstanding) → imports → constants
  → types → public API near the top → private helpers below, in the
  order the main flow uses them. Side effects are visible and late,
  never hidden in module initialization.
- One main concept per file; closely related small types may share.
  Around 300 lines is an inspection trigger: check whether the file
  still has one responsibility, then split on cohesion, not on count.
- Functions: guard clauses first (validate and exit early), then the
  main path at the lowest indentation. A function does one thing at
  one level of abstraction; if you need a comment to separate its
  phases, consider extracting them.
- Comments explain why, contract, algorithm, or limitation — never
  restate the code. A comment that contradicts the code is a defect;
  fix or delete it in the same change.
- Do not insert code arbitrarily to make a parameter or flag "work".
  If a declared parameter has no effect, either wire it through the
  existing design or remove it — never bend the algorithm or break a
  design principle to accommodate it. Declared parameters are a stable
  interface; internal geometry is not.

## 6. Writing and changing code

- **Match the surrounding code**: its naming, structure, error
  handling, and comment density. Consistency inside a project beats
  personal preference.
- **Smallest change that solves the problem.** Do not refactor
  unrelated code, rename things, or "improve" adjacent modules in the
  same change. Separate concerns into separate commits.
- **No speculative abstraction.** An interface is built only when a
  second real implementation exists or is scheduled, or a fake is
  needed to reproduce partial success/failure that integration tests
  cannot reach. No repository/interface layer for a hypothetical
  database swap.
- **Pure logic stays pure.** Domain rules take a snapshot and return a
  decision; they do not query databases, call networks, read clocks,
  or open transactions. The shell (handlers, jobs, UI) does I/O and
  calls the pure core. This is what makes the core testable.
- **External SDKs live behind capability-named adapters** (for example
  `payments/checkout.ts`, `email/send.ts`), one file per provider.
  SDK types never leak into domain or feature signatures. Swapping a
  provider means editing one file.
- **Errors**: one error format per project, converted at the boundary
  (HTTP layer, CLI, UI). Fail loudly on programmer error; handle
  expected failure explicitly. Never swallow an exception silently.
- **Secrets** come from environment variables only. No secret in
  version control, in a frontend build, or in logs. A `PUBLIC_`
  prefix is a naming convention, not a security boundary.
- **Dead code is deleted**, not commented out. Version control
  remembers it. The same for stale documentation and obsolete tests.

## 7. Tests and verification

- Tests live beside the code they test (unit) or in `tests/`
  (integration, end-to-end). A bug fix ships with a test that fails
  before the fix and passes after, whenever the bug is reproducible
  in a test.
- Mechanism scripts (build, packaging, checks, automation) get
  persistent tests, run before and after changing the script. A check
  that has never caught anything is decoration: validate new checks
  by replaying a real past failure and confirming the check catches
  it.
- Verify by running, not by reading: build, run the test suite, and
  exercise the changed behavior the way a user would (real input,
  real clicks or requests) before reporting done. "The code looks
  right" is not verification. Evidence must be newer than the build
  it claims to verify.
- Never weaken a test, a linter rule, or a type to make a change
  pass. If a warning list exists, drive it to zero by fixing causes
  (including changing the architecture) rather than recording warnings
  as accepted debt.
- Report honestly: what was verified, how, and what remains
  unverified. A failing or skipped check is stated, not omitted.

## 8. Git workflow (summary)

Full version: `docs/git-workflow.md`.

- `main` is the only long-lived branch, always buildable, tests
  passing. No `develop`. Nobody commits directly to `main`; work lands
  through short-lived branches (aim: merge within about two days),
  named `feat/<topic>`, `fix/<topic>`, `refactor/<topic>`,
  `docs/<topic>`, `chore/<topic>`.
- One agent or person, one worktree, own branch only. Never commit,
  rebase, or force-push someone else's branch.
- One commit = one intent. Light Conventional Commits
  (`feat:`, `fix:`, `docs:`, `refactor:`, `perf:`, `test:`, `build:`,
  `ci:`, `chore:`, `revert:`, `style:` — same set as
  `docs/git-workflow.md`),
  imperative subject, body only when the why needs it. No AI
  signature or attribution trailer in commit messages; provenance
  belongs in task records and reports, not in history.
- Merge by size: squash small or noisy branches into one clean commit;
  keep the sequence for large curated branches. Build and tests pass
  on the merge result before it lands. Delete branch and worktree
  after merge.
- Before any history rewrite, create a backup ref. Force-push only
  your own branch, only with `--force-with-lease
  --force-if-includes`, naming remote and branch. Never force-push
  `main`.
- Push and merge happen as one batch the human approves; commits
  on your own branch need no approval.
- Tags mark releases only (`vX.Y.Z`). Release packages are rebuilt
  from tagged source plus the packaging script, not kept as files.
- Generated intermediates are gitignored; source assets (including
  store/portal artwork and copy that cannot be trivially regenerated)
  are committed. The repository must be able to reproduce what was
  shipped.
- Existing projects are not restructured just to match these rules.
  Apply them to new work and to areas already being changed.

## 9. Domain skeletons

- Web game: `docs/web-game-skeleton.md` — scenes / entities / systems
  / core / services, with platform SDKs wrapped per portal.
- Web service: `docs/web-service-skeleton.md` — static site plus tiny
  API, and backend service with database, auth, and jobs; boundary
  processing order, default-deny access control, idempotent jobs and
  webhooks, evolution triggers.

Read the skeleton when starting that kind of project or when crossing
its evolution triggers (a game gaining a portal or mechanic layer; a
service gaining state, auth, payments, webhooks, or durable work).
