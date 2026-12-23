# Git workflow conventions

Context: one human plus multiple AI agents working in the same
repositories. The design goal is the least ritual that keeps `main`
trustworthy: few branches, short lifetimes, one merge policy decided
by size, and the human gate at batched push/merge — not at every
commit.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are used
as in RFC 2119. They mark intent; see Enforcement for what is
actually machine-checked versus convention.

## Branch model

- `main` is the only long-lived branch and the default branch.
- There is no `develop` branch. Do not create one, and do not set a
  repository's default branch to anything but `main`.
- `main` MUST always be buildable and its tests MUST pass. A merge
  that breaks the build or tests does not land; fix it on the branch
  first, or revert the merge immediately if breakage is found after.
- Nobody commits directly to `main` — not agents, not the human. All work lands through a branch merge (see Merge policy).
- Tags mark releases only: tag a release `vX.Y.Z`, not every commit.
  Untagged commits on `main` are normal.
- Exception: a short-lived `release/x.y` branch MAY be cut from a
  release tag to patch a shipped version without dragging in
  unreleased work. It merges back to `main` and is deleted. This is
  the only standing exception to "branch from `main`".

## Work branches

- Branch from current `main`. Name by kind and topic:
  `feat/<topic>`, `fix/<topic>`, `refactor/<topic>`, `docs/<topic>`,
  `chore/<topic>` (topic in kebab-case).
- Branches are short-lived: aim to merge within about two days.
  A branch living longer is a signal to split the work into smaller
  merges, not to keep accumulating. If a later slice depends on an
  unmerged earlier one, stack a branch on it rather than growing one
  giant branch.
- One agent, one worktree: each agent working in a repository gets
  its own `git worktree` directory and its own branch. Agents MUST
  NOT share a checkout or an index, and MUST NOT commit, rebase, or
  force-push another agent's branch — another agent's branch is
  shared history from your point of view.
- Delete the branch and its worktree after merge.

## Repository setup

For a new repository:

1. `git init -b main`
2. Initial commit (README and/or `.gitignore`) so `main` exists.
3. Leave the GitHub default branch as `main`. No `develop`.
4. Add a `.gitignore` covering generated intermediates (see
   What belongs in version control) before the first real commit.
5. Every project has git before work is dispatched to it.

Existing repositories are not rewritten to match this document:
stop creating `develop`, merge and delete it where it exists, and
set the default branch back to `main`.

## Commits

### Granularity

- One commit = one functional intent, regardless of file count.
  Several files changed for the same reason go in one commit; one
  file changed for two reasons is split into two commits.
- To split a file across commits non-interactively, use a trimmed
  patch: `git diff <file> > full.patch`, edit it down to this
  commit's hunks, `git apply --cached full.patch`, commit, repeat
  for the remainder. `git add -p` MUST NOT be relied on in
  non-interactive agent sessions.
- Agents commit freely on their own branch without asking the human to
  confirm each grouping. State the grouping in the work report
  instead. Ask first only when the grouping is genuinely ambiguous
  or destructive (deletions, renames, history rewrites of anything
  already pushed).

### Message format (light Conventional Commits)

```
<type>[optional scope]: <description>

[optional body]
```

- Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`,
  `build`, `ci`, `chore`, `revert`, `style`. Use the closest one;
  do not invent new types.
- Description: imperative mood, lowercase after the colon, no
  trailing period, aim under 50 characters and never pad past ~72.
  Example: `fix: prevent race in request queue`.
- Body only when the subject cannot carry the why: explain why,
  not what — the diff shows what. Wrap at ~72 characters.
- Breaking change: `feat!:` (or `BREAKING CHANGE:` in the body,
  uppercase). Rare in these projects; mark it when it happens.
- Release commits carry the version number (existing rule), e.g.
  `chore(release): v1.2.1`, and get the matching local tag.

This is deliberately light: the type prefix and one-intent rule are
the load-bearing parts (they keep history scannable and leave the
door open to release automation later). Do not add ceremony —
no mandatory body, no footer templates, no scope taxonomy.

### No AI signature

- Commit messages MUST NOT contain `Co-Authored-By`, an AI
  signature, or any agent-attribution trailer (`Agent:`, `Task:`,
  "Generated with …", etc.). No exceptions.
- Provenance lives outside commit messages: task records, the
  orchestration log, and work reports carry who did what and why.
  A commit message describes the change, nothing else.

## Merge policy (one policy, by size)

Decide by the size and quality of the branch, not by ritual:

- **Small branch** (a few commits, one intent, or noisy
  work-in-progress commits): squash-merge into `main` as one clean
  Conventional Commits subject. The squashed subject must describe
  the whole change; write it fresh rather than inheriting a WIP
  message.
- **Large branch** (a curated sequence of atomic one-intent commits
  worth reading later, e.g. a multi-step feature): keep the
  sequence — rebase it onto current `main`, then merge so the
  individual commits land intact. Do not squash away a sequence
  that carries real information.
- Either way: branch is rebased or merged up to date with `main`,
  build and tests pass on the result before it lands, and the
  branch is deleted after merging.
- No mandatory `--no-ff`, no mandatory linear history. The size
  rule above is the whole policy.

## History rewriting and force-push

- Cleaning up your own branch before merge is expected: fixup
  commits (`git commit --fixup=<sha>`) plus autosquash, or a
  scripted rebase (`GIT_SEQUENCE_EDITOR` driving the todo list
  non-interactively). Interactive `git rebase -i` in a terminal is
  not required and agents MUST NOT depend on it.
- Before any history rewrite, create a backup ref first, e.g.
  `git branch backup/<branch>-<yyyymmdd-hhmm>` (or a
  `refs/backup/…` ref), so the pre-rewrite state is recoverable.
  Delete the backup once the merge has landed and is verified.
- `git reset --soft <base>` plus recommit is acceptable for a total
  squash of your own unmerged branch; the backup-ref rule applies.
- Force-push: own branch only, and only as
  `git push --force-with-lease --force-if-includes origin <branch>`,
  naming remote and branch explicitly. Plain `--force` MUST NOT be
  used. `main` and `release/*` MUST NEVER be force-pushed, and
  neither may another agent's branch.

## Approval and pushing

- The human gate is the batched push/merge, not the commit. Agents
  accumulate work on their branch, then present one batch for human
  approval: what will be pushed/merged, in one list. Batch everything
  into one push so the human approves once.
- If the project has a push gate script (secret scan, tests, commit
  message shape, branch checks), pushes go through it, never around
  it. The gate should refuse ambiguous targets: never default to
  `main` when the branch was not named explicitly.
- Backup pushes of your own non-`main` branch may skip the approval
  batch, but never the secret scan, which covers full git history,
  not just the working tree.
- If `main` is broken, revert the breaking merge first; do not pile
  fix-forward commits onto a broken `main`.
- Merging to `main` likewise happens in the approved batch, after
  build/tests pass on the merge result.
- Release packages are not kept as files; rebuild from the tagged
  source plus the project packaging script.

## What belongs in version control

- Generated intermediates are gitignored: build output (`dist/`,
  `build/`), caches, `node_modules/`, temporary exports, and
  anything a script can regenerate from committed source. If it can
  be rebuilt, it is not committed.
- Source assets ARE committed, including assets made for a
  store or portal listing (cover art, preview images, listing copy) when
  they are the source of truth or not trivially regenerable — the
  repository must be able to reproduce what was submitted.
  Regenerable renders of a committed source follow the
  intermediates rule.
- Secrets never enter version control; `.env.example` (names only)
  may, `.env` may not.

## Enforcement (honest limits)

- Know what your hosting plan actually enforces. On some plans,
  branch protection and rulesets for private repositories require a
  paid tier; without them there is **no server-side hard gate** — the
  host will not stop a direct push to `main` or a force-push.
- A local push script is a guardrail, not enforcement. It binds only
  agents that route through it. An agent on another machine pushing
  directly bypasses it, so the rules above must also be stated in
  that machine's instructions, and violations are caught by
  reconciliation — checking `main`'s history and branch state — not
  prevented by the server.
- Where a rule can be checked by script (commit-message shape,
  branch age, force-push refusal, tests before merge), add the check
  to the push gate with tests, instead of relying on agents
  remembering this file. Validate each new check by replaying a real
  past violation.
- If the repository gains server-side protection (paid plan or public
  repository), enable rulesets (no force-push on `main`, required
  checks) and update this section; until then, do not describe the
  gate as stronger than it is.

## Summary

`main` only, always buildable, no direct commits, tags for releases.
Short-lived branches (~2 days), one worktree per agent. One intent
per commit, light Conventional Commits, no AI signature at all.
Agents commit freely on their own branch; the human approves the batched
push/merge. Squash small branches, keep the sequence for large
ones. Scripted rebase with a backup ref; force-push only your own
branch with `--force-with-lease --force-if-includes`. Generated
intermediates gitignored; source assets committed. A push script is
a guardrail, not enforcement, unless the host enforces rules
server-side.
