---
name: LivaRava Coding Agent Workflow
description: "Use when planning or carrying out coding-agent tasks, coordinating agents, reviewing changes, or preparing a commit handoff."
applyTo: "**"
---
# Coding Agent Workflow and Commit Cadence Canon

| Field | Value |
|---|---|
| Status | Draft — pending approval |
| Version | 0.1 |
| Date | 2026-12-19 |
| Owner | Developer |
| Scope | All LivaRava Git repositories where coding agents work |
| Related standard | [Commit Messages](./commit.md) |

This document is a proposal, not active workflow policy. Until the Developer
approves it, follow the existing project instructions; keep the rollout blocks
in the entry points inactive.

## 1. Purpose

Keep agent changes small enough for the Developer to review before they enter
Git history. Preserve a clear record of what changed, how it was verified, and
which commit to revert if a change causes a regression.

## 2. Principles

1. **One agent task should produce one logical commit.** Split larger work into
   independently reviewable tasks.
2. **The Developer controls Git and release operations.** The agent prepares
   and verifies changes. The Developer reviews, approves, stages, commits,
   pushes, merges, squashes and reverts them, and publishes releases.
3. **Start new tasks from a clean working tree.** An existing task may resume
   in its existing worktree with its in-progress changes.
4. **Review the diff before committing.** The Developer reviews the changes
   and checks the proposed commit message against `commit.md`.
5. **Keep recovery scoped to the task.** If the Developer rejects a result,
   identify the affected changes before reverting them or restarting with a
   revised prompt.

## 3. Workflow

| Step | Role | Action |
|---|---|---|
| 1 | Developer | Check the current branch and `git status`; prepare a clean working tree for a new task. Preserve existing work before starting. |
| 2 | Developer | Create or select a `feature/*`, `hotfix/*` or `release/*` branch and prepare a separate worktree when agents will work concurrently. |
| 3 | Developer | Define the task with the header and `GIT RULES` in section 7. |
| 4 | Agent | Work within the task scope. Run applicable build and test checks. Report any check that could not be completed and follow Developer-Assisted Verification below. |
| 5 | Agent | Summarize the changes and verification results. Propose a commit message that follows `commit.md`. |
| 6 | Developer | Review staged, unstaged and untracked changes as applicable. Check the proposed message against `commit.md`. |
| 7 | Developer | Stage and commit accepted changes, or selectively revert the rejected task changes. |

### Developer-Assisted Verification

Use this procedure when a mandatory check cannot be executed by the agent
because of an environment, permission or infrastructure limit. The Developer
provides execution access; the agent keeps responsibility for diagnosis, fixes
and verification.

1. **Identify the blocker.** State the exact blocker and list every mandatory
   check that is incomplete. A blocked or unexecuted check never counts as
   passed.
2. **Ask the Developer to run the check.** Request it explicitly, for an
   authorized environment. For each check give the exact working directory,
   ready-to-run project commands or browser steps, and the expected result.
3. **Request complete evidence.**
   - Terminal checks: provide commands that save stdout, stderr and the exit
     status to a log file, and print only a short summary and the log path.
   - Browser checks: name the observations or artifacts required, such as the
     URL, the visible result, console errors or a screenshot.
4. **Analyze the returned evidence.** Distinguish a blocked check from a failed
   check, and a regression caused by the task from a pre-existing failure. Fix
   regressions within the task scope and repeat the required checks until they
   pass. Document any pre-existing failure that affects acceptance and
   coordinate it with the Developer.

Use approved project procedures, preserve active services and keep tests
intact. Do not bypass an execution restriction by changing infrastructure,
permissions or configuration without authorization.

Implementation, verification, acceptance and commit readiness are separate
states. Report the task with one of these statuses:

| Status | Meaning |
|---|---|
| IMPLEMENTED — VERIFICATION PENDING | Implementation is complete and mandatory checks remain incomplete. |
| WAITING FOR DEVELOPER VERIFICATION | The Developer has been asked to run the checks and the evidence is pending. |
| READY FOR ACCEPTANCE | All mandatory checks passed and their results are recorded. |

The task stays open while mandatory verification is incomplete. The status
moves from the first row to the second when the request is sent, and to the
third only after the returned evidence shows every mandatory check passing.
While verification is incomplete, the agent does not declare the task accepted
or the change ready to commit. After acceptance, the commit rules in section 4
and `commit.md` apply unchanged.

### Autonomous Verification and Agent Permissions

**AV.5 — Approved by CTO on 2026-12-21.** This section is approved. The
overall canon status stays Draft — pending approval.

Autonomous verification is the default. Developer-Assisted Verification above
is the fallback for a mandatory check that is blocked.

1. **Run the checks.** Run every applicable check that the environment and the
   agent's permissions authorize. Record the actual results, with counts.
2. **Investigate failures.** Fix regressions caused by the task within its
   scope and rerun the checks until they pass. Document pre-existing failures.
3. **Fall back when blocked.** If a mandatory check cannot run, follow
   Developer-Assisted Verification. Do not widen permissions or change
   infrastructure to get around the block.
4. **Keep the handoff sequence.** Agent report, ChatGPT review, CTO acceptance,
   Developer commit. Acceptance, commit and scope-protection rules are
   unchanged by this section.

#### Reference permission setup

The Developer may allow a small set of read-only or verification targets so
that agents run them without a manual approval. Verified on `livarava-develop`
in the Community checkout:

| Agent | File | Entries |
|---|---|---|
| Codex | `~/.codex/rules/default.rules` | `prefix_rule(pattern=["make", "status"], decision="allow")`, `prefix_rule(pattern=["make", "test"], decision="allow")`, `prefix_rule(pattern=["make", "lint"], decision="allow")` |
| Claude Code | `~/.claude/settings.json`, `permissions.allow` | `"Bash(make status)"`, `"Bash(make test)"`, `"Bash(make lint)"` |

These entries are additions to existing configuration, never a replacement.
The Developer applies them as follows:

1. Back up each file before editing, for example `cp <file> <file>.bak`.
2. Review the `status`, `test` and `lint` target definitions and every recipe
   dependency they call, and confirm that none builds, restarts, deploys or
   otherwise changes infrastructure.
3. Merge the entries into the existing configuration. Keep existing entries and
   sandbox settings.
4. Start a fresh agent session; running sessions do not reload the files.
5. Verify the behavior: each of the three targets runs without an approval
   prompt, and any other target or command still asks.
6. Roll back by restoring the backup, or by removing only the added entries.

Scope of these permissions:

- User-level permissions are global: they apply to every checkout the agent
  opens on that host, not only the one that was verified.
- A Make target executes repository-controlled code. The command match does
  not confine what the recipe or its dependencies do, so review a repository's
  Makefile before relying on the entry there.
- A verification result in one checkout does not authorize similarly named
  targets in other checkouts.
- Preserve sandbox settings. Do not grant blanket Make, Docker or sudo
  permissions, change Docker socket access, or add approvals for build,
  restart, deployment or other infrastructure operations.

#### Community reference result, 21.12.2026

On `livarava-develop`, both agents accessed Docker and ran `make status`,
`make test` and `make lint` without a manual approval. Tests passed 28/28.
Lint reported 0 errors and 84 warnings. Production builds, other targets, other
repositories and Copilot are not verified.

Open decisions: whether to extend the setup to other repositories, and whether
LivaRava CLI should manage this configuration. The second is a separate
follow-up.

### Agent Session Lifecycle

This rule applies to Codex, Claude Code and GitHub Copilot.

- After completing a logical block, or before starting an independent task,
  recommend a fresh session when a fresh context would improve efficiency.
  Signal it with exactly: **🔴 STOP — NEW SESSION RECOMMENDED**.
- With the signal, give a short handoff: the task and branch, the completed
  work, the relevant files, the actual verification results, the pending checks
  or decisions, and the next action.
- Continue an in-progress task in the current session while its context
  remains useful.
- The signal recommends a session transition only. It does not record
  acceptance and does not close an outstanding check; Developer-Assisted
  Verification and the acceptance sequence still apply.

### Resource Allocation

This rule applies to Codex, Claude Code and GitHub Copilot.

- Follow the current development priorities.
- Check for overlapping work before duplicating effort.
- Use the minimum sufficient context, tooling and verification for the task.
- Report concrete opportunities to reduce repeated work or resource use.
- Choose models, agent versions and reasoning levels according to current
  task needs.
- Resource savings never remove a mandatory check or its evidence. Autonomous
  Verification and Developer-Assisted Verification apply unchanged.

## 4. Commit cadence and size

- Commit after each accepted logical change. A typical task may take 15–60
  minutes of active work.
- Aim for a diff the Developer can review in 5–10 minutes. Roughly 300–400
  changed lines is a planning guideline. If a change loses atomicity or
  becomes too large for one focused review, the agent stops and reports a
  proposed split.
- Keep unrelated refactoring, functionality and formatting in separate tasks.
  Include supporting edits in the same commit when required for that logical
  change.
- Follow `commit.md` for every commit message, including its merge-commit
  rule. The agent proposes the message and the Developer verifies it before
  committing.
- Use agent checkpoints for recovery within a session. Use Developer-reviewed
  commits for durable repository history.

## 5. Branches and parallel work

| Branch | Policy |
|---|---|
| `master` | Verified release state. |
| `develop` | Working integration state with passing applicable build and test checks. |
| `feature/*` | Focused feature development and other planned changes. |
| `hotfix/*` | Focused bug fixes under the existing Git-flow. |
| `release/*` | Narrowly scoped release preparation, such as version updates, changelog finalization and approved release-blocking fixes. |

Agents work only in the current `feature/*`, `hotfix/*` or `release/*` branch
prepared by the Developer. Direct agent edits on `master` and `develop` are
prohibited. Release changes stay small and reviewable. If a release blocker
requires substantial changes, stop and report the scope to the Developer
before expanding the diff; the Developer decides whether to move the work to
a separate branch or postpone the release.

For concurrent work, each task uses a separate worktree and branch. Assign
distinct files to concurrent tasks. If tasks need the same files, sequence the
edits. The Developer reviews and merges branches in order and decides whether
to squash intermediate commits when merging into `develop`.

## 6. Recovery

| Situation | Developer action |
|---|---|
| An uncommitted result is rejected | The Developer inspects staged, unstaged and untracked changes. Revert only changes attributable to the rejected task. Review the exact list of new files before removing any. Refine the prompt before restarting. |
| A committed change needs to be undone | Review and revert the relevant commit with `git revert <hash>`. |
| A feature, hotfix or release branch is abandoned | The Developer identifies and preserves any work worth retaining, then decides whether to remove the branch and restart from `develop`. |

Do not use blanket restore or clean commands as the default rollback procedure.
When task changes overlap other work or cannot be safely distinguished, stop
and resolve the rollback scope with the Developer.

## 7. Agent task template

Start each task with this header:

```text
AGENT: <agent name>
SCOPE: <repository or module>
TASK: <ID — title>
PRIORITY: <P0 / P1 / P2>
WORKING DIRECTORY: <path>
```

Include this Git rules block:

```text
GIT RULES:
- Do NOT stage files or run git commit, git commit --amend, git push,
  git rebase, git reset, git merge, git revert, tag, or other operations that
  alter Git history or publish a release. Leave these operations to the
  Developer.
- Work only in the current feature/*, hotfix/* or release/* branch prepared by
  the Developer. Direct edits on master and develop are prohibited.
- Keep release/* changes narrowly scoped to release preparation, such as
  version updates, changelog finalization and approved release-blocking fixes.
  If a blocker needs substantial changes, stop and report the scope; the
  Developer decides whether to move work to another branch or postpone release.
- Keep the change focused on this task.
- If the change loses atomicity or becomes too large for one focused review,
  stop and report a proposed split. Treat 300–400 changed lines as a planning
  guideline; a typical task may take 15–60 minutes.
- Check the working tree and branch before editing. Start a new task clean;
  resume only the same task in its existing worktree. Use a separate worktree
  and branch for concurrent tasks, and sequence edits to shared files.
- Run applicable checks, report results, and propose a commit message. Read
  /home/smart/livarava-instructions/technology/commit.md first; if unavailable,
  report that before proposing a message.
```

For `release/*`, keep changes small and reviewable. If a release blocker
requires substantial changes, stop before expanding the diff and report it to
the Developer. The Developer decides whether to move the work to another
branch or postpone release.

Use the equivalent path to the canonical `technology/commit.md` when the
repository is checked out elsewhere. The Developer reviews, approves, stages
and performs Git and release operations after accepting the result.

## 8. Decisions pending approval

- [ ] One accepted agent task corresponds to one logical commit.
- [ ] The Developer reviews each diff and checks the commit message against
  `commit.md` before committing.
- [ ] Cadence and diff-size ranges serve as planning guidelines. Reviewability
  and atomicity govern when an agent stops.
- [ ] Before editing, the branch and working tree are checked. New tasks start
  clean; existing tasks may resume with their in-progress changes in the same
  worktree.
- [ ] `feature/*` is for focused feature development and planned changes;
  `hotfix/*` is for focused bug fixes; `release/*` is limited to narrow
  preparation and approved release-blocking fixes.
- [ ] Direct agent edits on `master` and `develop` are prohibited.
- [ ] Concurrent tasks use separate worktrees and branches; overlapping file
  edits are sequenced. Release blockers needing substantial work are reported
  before expansion, with branch or postponement decided by the Developer.
- [ ] The Developer selectively reverts rejected changes and decides whether
  to squash at merge time.
- [ ] Every agent task includes the standard header and `GIT RULES` block.
- [ ] Entry points retain this policy as inactive rollout material until the
  Developer approves the canon, then activate it consistently.

After the Developer approves the canon, set the status to **Approved** and the
version to **1.0**. Until then, keep **Draft — pending approval** and version
**0.1**.

## 9. Adoption

After approval, activate the marked rollout blocks in the Codex, Claude Code
and GitHub Copilot entry points. Start with `livarava-sparks` and
`livarava-accounts` as proposed pilot repositories. Review the pilot results
with the Developer before extending the rollout to other projects.
