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
| 4 | Agent | Work within the task scope. Run applicable build and test checks and report any checks that could not be completed. |
| 5 | Agent | Summarize the changes and verification results. Propose a commit message that follows `commit.md`. |
| 6 | Developer | Review staged, unstaged and untracked changes as applicable. Check the proposed message against `commit.md`. |
| 7 | Developer | Stage and commit accepted changes, or selectively revert the rejected task changes. |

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
