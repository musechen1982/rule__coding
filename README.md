# AI coding rules

A generic, tool-agnostic rule set for AI coding agents: project
structure, code writing and changing, tests and verification, and git
workflow. No specific agent, editor, or platform is assumed.

## How to use

Copy `AGENTS.md` into your project root. Most coding agents read it
automatically; for agents that use a different instruction filename,
point that file at `AGENTS.md` or copy the contents.

Optionally copy `docs/` as well for the domain skeletons and the full
git workflow:

- `docs/web-game-skeleton.md` — web game layout: scenes / entities /
  systems / core / services.
- `docs/web-service-skeleton.md` — web service layouts, boundary
  processing order, access control, idempotency, evolution triggers.
- `docs/git-workflow.md` — branch model, commits, merge policy,
  force-push rules, enforcement limits.

`AGENTS.md` stands on its own if you copy only that file.

## Principles in one paragraph

Change locality decides structure: one feature change touches only its
own block. Dependency direction is explicit and one-way. One
responsibility per file, named after its concept, no junk-drawer
folders. Code is ordered for reading: purpose, main flow, helpers,
side effects last. Anything a tool can enforce is enforced by tool.
Verification means running the thing, not reading it. Git keeps
`main` always buildable, with short-lived branches and one intent per
commit.

Numbers in these rules are inspection triggers, not hard limits.
Existing projects are not restructured just to match; apply the rules
to new work and to areas already being changed.

## Who this is for

Anyone using an AI coding agent (or a human team) who wants the agent
to stop restructuring projects at random, keep changes local, verify
by running code instead of asserting, and keep git history readable.
The rules are deliberately generic: they were distilled from real
agent-assisted projects but name no tool, vendor, or codebase.

## Quick start

1. Copy `AGENTS.md` to your project root and commit it.
2. If your agent reads a different instruction file, make that file
   point at `AGENTS.md` (one line is enough) instead of forking the
   rules into two copies that drift.
3. Optionally copy `docs/` for the web-game and web-service
   skeletons and the full git workflow; read the skeleton that
   matches your project type before starting a new project.
4. Tell your agent to follow the rules for new work. Do not
   restructure an existing project just to match; apply the rules
   to new code and to areas already being changed.

## What is inside

- `AGENTS.md` — the standalone rule set: structure, code order,
  naming, tests and verification, git basics.
- `docs/web-game-skeleton.md` — layout for browser games.
- `docs/web-service-skeleton.md` — layout and boundary rules for
  web services.
- `docs/git-workflow.md` — branch model, commit format, merge
  policy, force-push and enforcement limits.

## Adapting

Fork and edit freely for your team. Keep the load-bearing ideas
(change locality, explicit dependency direction, tool-enforced
rules, verification by running) and drop or tune the rest; numbers
in the text are inspection triggers, not hard limits.

## License

CC0 1.0 Universal — public domain dedication; use freely, no attribution required. See `LICENSE`.
