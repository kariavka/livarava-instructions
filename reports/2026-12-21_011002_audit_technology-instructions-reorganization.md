---
title: Technology Instructions Reorganization Audit and Migration Proposal
date: 2026-12-21
created: 2026-12-21T01:10:02Z
updated: 2026-12-21T01:10:02Z
type: audit
scope: technology-instructions-reorganization
project: livarava-instructions
agent: Claude Code (claude-sonnet-5-5)
branch: feature/sparks
commit: bb18ce0
status: complete-source-only
---

# Technology Instructions Reorganization Audit and Migration Proposal (INST.1–INST.5)

Read-only audit of instructions and configuration. Nothing was moved, renamed, edited or activated. The only writes are this report and its row in `reports/README.md`. Nothing here is an approved standard; the CTO decides. Evidence is the checkout at `bb18ce0` on `feature/sparks` (working tree: only untracked `reports/`), plus read-only inspection of host configuration. No editor, Copilot, Codex or Claude Code session was started, so every runtime behaviour is marked **unverified**.

Inputs read in full: `reports/2026-12-21_005515_audit_frontend-architecture.md` (FA) and `livarava-community/reports/2026-12-21_004043_audit_sparks-ui-root-cause.md` (SUI). Both are source-only audits.

## 1. Executive summary

1. **29 files, 270,070 bytes** sit flat in `technology/`: 27 instruction documents plus `README.md` and `AGENTS.md`. All 27 carry `applyTo`; 8 lack a `name` field (`conventions`, `docstring`, `favicon`, `i18n`, `reports`, `versioning`, plus the two index files that have no front matter).
2. **Proposed split:** 9 stay Common in `technology/`, 3 move to `technology/backend/`, 17 move to `technology/frontend/`. Two documents are Mixed and need a content split, not just a move: `assistant.md` and `datetime.md`. `privacy.md` is Mixed but should stay Common for now.
3. **The migration breaks little inside the repository, and a lot outside it.** All three in-repo entry points (`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`) link only to files that stay (`technology/agent-workflow.md`, `technology/commit.md`, the two READMEs). The exposure is the private `~/.claude/CLAUDE.md` index, which names rules by bare stem, and the three duplicate basenames the new layout creates (`tests.md` ×3).
4. **Seven references are already broken before any move** (section 6.1). The most important: Codex reads the root `AGENTS.md`, not `technology/AGENTS.md` as `README.md` claims; the Copilot commit-message setting points at a file that no longer exists; two links point at a never-committed `agent-workflow-rollout-template.md`.
5. **The approved frontend test rule is not written in any instruction file.** "Automated frontend tests use mocks or isolated test data and never create or modify real Backend resources" appears nowhere in `technology/` (grep: no match). It exists only in the task brief. It must be written into `frontend/tests.md` as part of the migration, not assumed to be carried over.
6. **`tests.md` §8 is backend-only content in the shared file** (`localhost:5001`, `tests/__init__.py`, Flask client). It should move to `backend/tests.md`.
7. **No file defines the verification levels** (source, API contract, runtime, regression, visual). SUI found five UI correction rounds made blind, with "parity" claims that were source-level only. A shared vocabulary belongs in `technology/tests.md`.

## 2. INST.1 — Inventory

Approval status is shown only where the file documents it. "Undocumented" means the file states no approval state; it does not mean unapproved. `applyTo` is abbreviated; the authoritative value is the file's front matter.

| # | Path | Responsibility | Lines | Approval status | applyTo |
|---|---|---|---|---|---|
| 1 | `technology/README.md` | Technology index; discovery pointers | 26 | Undocumented | none (no front matter) |
| 2 | `technology/AGENTS.md` | "Global instructions" for agents: discovery, assistant message formatting, communication language | 42 | Undocumented | none |
| 3 | `technology/agent-workflow.md` | Coding-agent task lifecycle, branch policy, commit cadence | 184 | **Draft — pending approval**, v0.1 (own table) | `**` |
| 4 | `technology/analytics.md` | Google Analytics / gtag | 34 | Undocumented | `**/*.{js,jsx,ts,tsx}` |
| 5 | `technology/api.md` | Frontend API client (`lib/Api.js`), redux-bees retirement | 78 | Undocumented | `**/lib/Api.js`, `package.json`, lockfiles |
| 6 | `technology/assistant.md` | Assistant/chat UI **and** server contract | 396 | Undocumented | `*Assistant*`, `*Chat*`, `components/chat/**`, `styles/**/*.{css,scss}`, `livarava/ai/chat/**/*.py` |
| 7 | `technology/auth.md` | Session, SSO callback, token storage | 57 | Undocumented | `**/*.{js,jsx,ts,tsx}` |
| 8 | `technology/commit.md` | Commit message format | 114 | Undocumented | `**` |
| 9 | `technology/consent.md` | Consent component | 250 | Undocumented | `lib/Consent.js`, `components/consent/**`, `_app.js`, `_document.js`, `locales/**`… |
| 10 | `technology/conventions.md` | Model field naming, JSON:API serialization, deprecation, **Security Architecture Canon** (§6) | 291 | §6 **approved by the CTO 2026-12-17** (own text, `CHANGELOG.md`) | `**/livarava/**/*.py` |
| 11 | `technology/cookie.md` | Cookie / storage component | 179 | Undocumented | `lib/Cookie.js`, `lib/Storage.js`, `components/consent/**`, `pages/api/**`… |
| 12 | `technology/datetime.md` | Display timezone, API v2 date reading, what the API owes the client | 160 | Undocumented | `lib/DateTime.js`, `components/**`, `pages/**`, `lib/**`, `livarava/**/*.py` |
| 13 | `technology/docker.md` | Frontend dev deployment, container-to-Backend route, Compose, disk efficiency | 401 | Undocumented; CHANGELOG lists it as consolidated, Unreleased | `Dockerfile*`, `docker-compose*`, `.dockerignore`, `Makefile`, `README*`, `next.config.*` |
| 14 | `technology/docstring.md` | Python docstrings | 89 | Undocumented | `**/*.py` |
| 15 | `technology/favicon.md` | Favicon (current state, "do not improve yet") | 39 | Undocumented | `**/*.{html,htm,js,jsx,ts,tsx}` |
| 16 | `technology/footer.md` | Site footer | 36 | Undocumented | `components/**/footer/**`, `styles/footer.scss`, `lib/Navigation.js` |
| 17 | `technology/frontend.md` | Dependencies, ESLint/TS pins, package replacements | 150 | Undocumented | `package.json`, lockfiles, ESLint/TS config, `jsconfig.json`, `*Wrapper.js` |
| 18 | `technology/header.md` | Site header, menus, header search | 196 | Undocumented | `components/**/header/**`, `InputAutocomplete.js`, autocomplete redux, `header.scss`, `Navigation.js` |
| 19 | `technology/i18n.md` | Locale modes per project | 69 | Undocumented | `next.config.js`, `locales/**`, `pages/**` |
| 20 | `technology/makefile.md` | Makefile targets, Docker lifecycle recipes | 111 | Undocumented; CHANGELOG: seven targets, Unreleased | `**/Makefile`, `**/*.mk` |
| 21 | `technology/next.md` | `next.config`, aliases, dev flags | 67 | Undocumented | `next.config.*`, `jsconfig.json`, `tsconfig.json` |
| 22 | `technology/ports.md` | Development port registry (Backend 5001, infra listeners, frontends) | 198 | Undocumented; CHANGELOG: finalized, Unreleased | `Dockerfile*`, `docker-compose*`, `Makefile`, `next.config.*` |
| 23 | `technology/privacy.md` | Privacy rules, legal basis, third-party services, open findings | 203 | Undocumented | `**/*.{js,jsx,ts,tsx}` |
| 24 | `technology/reports.md` | Report naming, front matter, index | 152 | Undocumented | `**/reports/**` |
| 25 | `technology/style.md` | Design System Canon, Bootstrap first, "Best Implementation Wins", SCSS ownership | 131 | Undocumented; CHANGELOG: added, Unreleased | `**/*.{js,jsx,ts,tsx,scss,css,package.json,…lockfiles}` |
| 26 | `technology/tests.md` | Test rules for any language (§1–7) plus API integration target (§8) | 117 | Undocumented | `**/tests/**` |
| 27 | `technology/tests-backend.md` | Python `unittest` suites | 247 | Undocumented | `**/tests/test_*.py` |
| 28 | `technology/tests-frontend.md` | ESM `node --test` suites | 88 | Undocumented | `**/tests/*.test.mjs`, `components/**/*.js`, `lib/**/*.js` |
| 29 | `technology/versioning.md` | Instruction-set versioning | 35 | Undocumented | `**/livarava-instructions/**` |

Neighbouring instruction artefacts (outside `technology/`, in scope for INST.4): root `README.md`, `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `VERSION` (2.0.0), `Makefile` (git refresh/release only), `.github/copilot-instructions.md`, `strategy/` (6 files, untouched by this proposal).

`applyTo` observations that affect the move:

- No `applyTo` glob contains `technology/`, so **moving a file does not invalidate any glob.** Globs match files in product repos. The exceptions are `versioning.md` (`**/livarava-instructions/**`) and `reports.md` (`**/reports/**`), and both files stay.
- Broad globs load rules on unrelated edits: `tests-frontend.md` matches every `components/**/*.js` and `lib/**/*.js`; `assistant.md` matches every `styles/**/*.{css,scss}`; `style.md` matches every lockfile. Tightening these is outside this phase (see D-9).
- `api.md` and `frontend.md` both match `package.json` and lockfiles. This is existing overlap, not created by the move.

## 3. INST.2 — Classification and proposed destinations

Legend: **Common** = used by Backend and Frontend work or by the instruction repository itself. Actions: keep, move (pure `git mv`, no content change), consolidate, split.

| Current | Class | Destination | Action | Justification |
|---|---|---|---|---|
| `README.md` | Common | `technology/README.md` | keep + rewrite as 3-section index | Must index `backend/` and `frontend/` |
| `AGENTS.md` | Common | `technology/AGENTS.md` | keep; see D-3 | Not what Codex reads (6.1 #1) |
| `agent-workflow.md` | Common | `technology/agent-workflow.md` | keep | Draft; stays inactive. Cited by 3 entry points by path |
| `commit.md` | Common | `technology/commit.md` | keep | Hard-coded in VS Code settings, 3 repos, entry points |
| `reports.md` | Common | `technology/reports.md` | keep | Cited by `AGENTS.md`, README; used by every repo |
| `versioning.md` | Common | `technology/versioning.md` | keep (fix root links) | Governs this repository |
| `tests.md` | Common | `technology/tests.md` | keep; **split §8 out** | §1–7 are language-neutral; §8 is Backend |
| `ports.md` | Common | `technology/ports.md` | keep | Registry spans Backend 5001, infra, SSH forwards, frontends |
| `privacy.md` | Mixed | `technology/privacy.md` | keep; defer split | §1–4, 6–9 are policy for any component; §5 and the checklist are frontend. CLAUDE.md describes it as the policy root over consent/cookie. Open findings dated 2026-10-27 need a separate legal/product pass |
| `conventions.md` | Backend | `technology/backend/conventions.md` | move | `applyTo` is Python only; §2–3 Neo4j/PostgreSQL, §6 Security canon. §4 JSON:API is also read by frontends (via `api.md`, `datetime.md`); a pointer stays there |
| `docstring.md` | Backend | `technology/backend/docstring.md` | move | Python only |
| `tests-backend.md` | Backend | `technology/backend/tests.md` | move + rename; receives `tests.md` §8 | |
| `datetime.md` | **Mixed** | `technology/frontend/datetime.md` | **split** | §1–3, 5–9 are the frontend `lib/DateTime.js` module. §4 "What the API owes the frontend" (12 lines) is a Backend serialization duty and overlaps `conventions.md` §1.2 and §4. Move §4 into `backend/conventions.md`; leave a pointer. Avoids two canons for one timestamp rule |
| `assistant.md` | **Mixed** | `technology/frontend/assistant.md` + `technology/backend/assistant.md` | move whole first, **split later** | Frontend sections: shared component architecture, naming, entry point, before-chat, visual contract, active chat, responsive, validation. Server sections (about lines 202–376): chat ownership, workflow and API contract, existing workflows (catalogue in `livarava/ai/chat/workflow.py`), request resource context (`Context`), mail privacy. Roughly 44% of 396 lines is server contract |
| `api.md` | Frontend | `technology/frontend/api.md` | move | States it covers `lib/Api.js` only; Backend contract pointers stay as links |
| `analytics.md` | Frontend | `technology/frontend/analytics.md` | move | |
| `auth.md` | Frontend | `technology/frontend/auth.md` | move | `localStorage.session`, SSO callback. No Backend auth rules exist here (gap, section 7) |
| `consent.md` | Frontend | `technology/frontend/consent.md` | move | |
| `cookie.md` | Frontend | `technology/frontend/cookie.md` | move | |
| `favicon.md` | Frontend | `technology/frontend/favicon.md` | move | |
| `footer.md` | Frontend | `technology/frontend/footer.md` | move | |
| `header.md` | Frontend | `technology/frontend/header.md` | move | |
| `i18n.md` | Frontend | `technology/frontend/i18n.md` | move | |
| `next.md` | Frontend | `technology/frontend/next.md` | move | |
| `style.md` | Frontend | `technology/frontend/style.md` | move | Stays the Design System Canon; `architecture.md` must reference it, not restate it |
| `frontend.md` | Frontend | `technology/frontend/dependencies.md` (or keep `frontend.md`, D-7) | move (+ rename) | Content is dependency and tooling rules; `frontend/frontend.md` stutters |
| `docker.md` | Frontend | `technology/frontend/docker.md` | move; see D-4 | Title and §1–2 say "Frontend development deployment"; Node/Next throughout. Has a second H1 (`# Compose`, line 353) to normalise in a later content pass |
| `makefile.md` | Frontend | `technology/frontend/makefile.md` | move; see D-4 | Recipes are Docker/Next lifecycle |
| `tests-frontend.md` | Frontend | `technology/frontend/tests.md` | move + rename; receives the approved mock rule | |

**Result:** Common 9, Backend 3, Frontend 17 (= 29). New documents: `frontend/architecture.md` (confirmed destination, section 8). Not created in this phase: any Backend Architecture Canon.

**Duplicate-canon check.** The pairs that could become duplicate canons after the move, and the proposed owner:

| Topic | Owner | Other file keeps |
|---|---|---|
| Timestamp serialization | `backend/conventions.md` §1.2/§4 | `frontend/datetime.md` pointer |
| Port allocations | `ports.md` | `frontend/docker.md`, `frontend/makefile.md`, `frontend/next.md` link only |
| Design reuse, SCSS ownership | `frontend/style.md` | `frontend/architecture.md` links |
| Entity folders, layering, Redux pairs, shell-edit rule | `frontend/architecture.md` (future) | `style.md` and `header.md`/`footer.md` keep their own scope |
| Consent permission / storage / policy | `consent.md` / `cookie.md` / `privacy.md` | unchanged split |
| Assistant server contract | `backend/assistant.md` (after split) | `frontend/assistant.md` links |

## 4. INST.3 — Testing instructions

### 4.1 Mapping

| Rule | Current location | Target |
|---|---|---|
| Purpose, test-first, naming principle, coverage, determinism, fixture/mock lifecycle, commands | `tests.md` §1–7 | `technology/tests.md` (keep). Update its file table to `backend/tests.md` and `frontend/tests.md` |
| Shared API integration target (`localhost:5001`, `tests/__init__.py`, `get_api_url()`, sandbox escalation, in-process Flask client exemption) | `tests.md` §8 | `technology/backend/tests.md` (new section). Backend-only, and it contradicts nothing once moved |
| `unittest`, families, naming grammar, role vocabulary, storage-suite cleanup | `tests-backend.md` | `technology/backend/tests.md` |
| `.test.mjs` naming, `node --test`, `renderToStaticMarkup`, jsdom limits, adapter suites, mock reset | `tests-frontend.md` | `technology/frontend/tests.md` |
| Timezone suite requirements | `datetime.md` §8 | stays with `frontend/datetime.md` as a frontend-specific case |
| Verification vocabulary (new) | scattered | `technology/tests.md` new section |
| Frontend-never-touches-real-Backend rule (approved) | **not in any file** | `technology/frontend/tests.md`, with a one-line pointer in `tests.md` §6 |

### 4.2 Duplication

- Both language files open with the same "Read `tests.md` first" paragraph. That is intentional and cheap; keep it.
- `datetime.md` §8 restates determinism rules from `tests.md` §5 for timezones. Acceptable: it adds the DST and zone-ahead/behind cases.
- No substantive duplicate rule found between the three test files.

### 4.3 Contradictions

- **None between the three files.** The precedence rule ("the language file wins") is stated in `tests.md` and holds.
- **Latent tension, not a contradiction:** `tests.md` §6 and §8 and `tests-backend.md` §1 explicitly allow Backend suites to create and delete fixtures against the shared development API and database. The approved frontend rule forbids the same for frontend suites. This works only if the frontend file says so explicitly. Today it does not.
- `tests-frontend.md` says Node is not installed on the host and `make test` runs the suite in the container. SUI recorded `make test`, lint and build as blocked (Docker socket denied, no Node) for the whole Sparks UI effort. Instructions should say what to report when the only runner is unavailable (see 4.5).

### 4.4 Preserving the approved rule

Proposed text for `frontend/tests.md` (wording to be confirmed; the source is the task brief, not a file):

> Automated frontend tests use mocks or isolated test data. A frontend suite never creates, modifies or deletes a real Backend resource, and never depends on one that already exists. API behaviour is covered by stubbing `lib/Api.js` or the `fetch` boundary with fixtures shaped like the JSON:API contract. Real Backend behaviour is covered by Backend API suites (`backend/tests.md`) and by explicit, labelled runtime checks, not by the frontend suite.

### 4.5 Proposed verification vocabulary (for `technology/tests.md`)

A report or handoff states the highest level actually reached and names any level that was not run.

| Level | Meaning | Evidence | Typical owner |
|---|---|---|---|
| Source | Code read, lint, type or static checks | file and line, lint output | any |
| API contract | Request/response shape against `docs/api/v02/*` | frontend: mocked fixtures in `.test.mjs`; backend: HTTP suites per `backend/tests.md` | both |
| Runtime | App or service started and answering | URL, status code, container state | project Docker/Make |
| Regression | An existing suite re-run after a change; each fixed defect has a test that failed first (`tests.md` §2) | test names, counts | both |
| Visual | Rendered output compared in a real browser | screenshot or DOM inspection | frontend |

Rule to add: a source-level comparison must not be reported as visual or runtime verification. This is the direct lesson of SUI cause 7.

### 4.6 Gaps

1. The approved frontend mock rule (4.4).
2. Verification vocabulary (4.5).
3. No visual or browser verification standard exists; `tests-frontend.md` §3 mentions only server rendering and `jsdom`.
4. No frontend API-contract fixture standard, although `livarava-mail` and `livarava-business` have `JsonApi.test.mjs` as de facto models (FA).
5. `.mjs` helpers in `lib/` (Sparks, Community, Mail) are testable by Node but undocumented (FA-20); `tests-frontend.md` §1 asserts every `lib/` file is PascalCase and does not mention `.mjs` helpers.
6. No rule for what to report when the runner is blocked (SUI M). Proposed: report the level as "Source only; runner unavailable: <reason>".
7. `tests.md` §7 says to name changed suites in the commit message; `commit.md` was not checked for a matching rule (unverified).
8. `applyTo` for `tests-frontend.md` is far broader than "frontend tests" (section 2).

## 5. INST.4 — Dependency audit

### 5.1 In-repository references

All checked by reading the files and grepping links. "Break" means the link or instruction would point at a missing file after the move.

| Reference | Location | Target | Moves? | If target moved | Verify |
|---|---|---|---|---|---|
| Entry-point links | `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` | `technology/agent-workflow.md`, `technology/commit.md`, `technology/README.md`, `strategy/README.md` | No | No break | link check script (6.3) |
| Index links | `technology/README.md`, `technology/AGENTS.md` | `./agent-workflow.md`, `./commit.md`, `./reports.md`, `./versioning.md`, `../CHANGELOG.md` | No | No break | same |
| Rollout template | `technology/README.md` (1), `technology/AGENTS.md` (1) | `agent-workflow-rollout-template.md` | **File does not exist** | Already broken | decision D-5 |
| Versioning link | root `README.md` | `./versioning.md` | file is in `technology/` | Already broken | fix to `./technology/versioning.md` |
| `technology/ports.md` path | `docker.md` lines 24, 244, 260, 341 | `technology/ports.md` | No | No break | grep |
| `technology/makefile.md` path | `docker.md` lines 69, 218 | `technology/makefile.md` | **Yes → `technology/frontend/makefile.md`** | Break | grep |
| `technology/docker.md` path | `ports.md` line 10 | `technology/docker.md` | **Yes → `technology/frontend/docker.md`** | Break | grep |
| Absolute commit path | `agent-workflow.md` lines 139, 148; `commit.md` line 29 | `.../technology/commit.md` | No | No break | grep |
| Stem references in prose | many files | see matrix | Yes for most | Reader cannot find the file by stem | lexical grep, then manual |

Stem-reference matrix (lexical grep for `<stem>.md` or `` `<stem>` ``; hyphens count as word boundaries, so `frontend.md` also matches inside `tests-frontend.md`: treat the "frontend" row as probably over-counted and recheck by hand):

| Moved file | Referenced by (inside the repository) |
|---|---|
| `api.md` | `datetime.md`, `frontend.md`, `CHANGELOG.md` |
| `conventions.md` | `api.md`, `datetime.md`, `CHANGELOG.md` |
| `datetime.md` | `conventions.md` |
| `docker.md` | `frontend.md`, `makefile.md`, `next.md`, `ports.md` |
| `makefile.md` | `docker.md`, `frontend.md` |
| `next.md` | `api.md`, `auth.md`, `frontend.md` |
| `cookie.md` | `consent.md`, `frontend.md`, `privacy.md` |
| `consent.md` | `cookie.md`, `privacy.md` |
| `auth.md` | `cookie.md`, `i18n.md`, `privacy.md` |
| `i18n.md` | `makefile.md`, `next.md` |
| `style.md` | `consent.md`, `footer.md`, `header.md` |
| `header.md` | `i18n.md` |
| `docstring.md` | `tests-backend.md` |
| `tests-backend.md` | `tests.md` |
| `tests-frontend.md` | `datetime.md`, `tests.md` |
| `frontend.md` | `datetime.md`, `tests.md` (probably via `tests-frontend.md`) |
| `analytics.md`, `assistant.md`, `favicon.md`, `footer.md` | none found |

Cross-bucket links after the move (these need `../` or `backend/`/`frontend/` prefixes): frontend→backend `datetime`→`conventions`, `api`→`conventions`; frontend→common `docker`/`makefile`/`next`→`ports`, `frontend/tests`→`tests`, `consent`/`cookie`/`auth`→`privacy`; backend→common `backend/tests`→`tests`; common→frontend `ports`→`docker`, `tests`→`frontend/tests`; common→backend `tests`→`backend/tests`.

### 5.2 Agent entry points

| Agent | Entry | Verified resolution | Effect of the migration |
|---|---|---|---|
| **Claude Code** | `~/.claude/CLAUDE.md` (private, 6,071 bytes) plus repo `CLAUDE.md` | Repo `CLAUDE.md` links only to staying files. The private file names rules by bare stem in a table (`commit`, `tests`, `tests-backend`, `tests-frontend`, `docker`, …) with no directory | **Breaks by ambiguity.** Needs path-qualified names; `tests`/`tests-backend`/`tests-frontend` become `tests`, `backend/tests`, `frontend/tests`. Also stale: line 52 says `privacy.instructions.md`; the text says "127 KB of rules", the directory is 270 KB |
| **Codex** | `~/.codex/AGENTS.md` | `readlink -f` → `/home/smart/livarava-instructions/AGENTS.md` (root file). `README.md` claims it targets `technology/AGENTS.md`: **false** | Unaffected by moves. But `technology/AGENTS.md` (communication-language rule, message formatting) is reached by nothing except a link, so Codex never loads those rules (D-3) |
| **Copilot (chat)** | `chat.instructionsFilesLocations: {"/home/smart/instructions": true}` in `~/.vscode-server/data/User/settings.json`; `.github/copilot-instructions.md` in the repo | Folder exists via symlink. Files are plain `*.md`; they were renamed away from `*.instructions.md` in `93beb5b` | **Unverified:** whether VS Code discovers non-`.instructions.md` files at all, and whether it recurses into `technology/` today or into `technology/frontend/` after. If it does not recurse, the migration changes nothing for Copilot because `technology/` is already one level down |
| **Copilot (commit message)** | `github.copilot.chat.commitMessageGeneration.instructions` → `/home/smart/instructions/commit.md` | Target does not exist (`ls`: no such file). Correct path is `.../instructions/technology/commit.md` | Already broken; unaffected by the migration because `commit.md` stays |

### 5.3 Symlinks, sync and distribution

| Item | Verified state | Migration effect |
|---|---|---|
| `~/instructions` → `~/livarava-instructions` | symlink, resolves | none |
| `~/.vscode-server/data/User/prompts` → `~/instructions` | symlink, resolves | none |
| `~/livarava-ui/.instructions`, `~/livarava-cli/.instructions` → repo root | symlinks, resolve | none; subfolders are reachable through them |
| `~/.codex/AGENTS.md` → `../instructions/AGENTS.md` | resolves to root `AGENTS.md` | none |
| `~/.local/bin/lr-agents` | grep: no instruction-path references | none |
| Sync/distribution mechanism | **None found.** No script, hook or CI job copies instructions into product repos. Product repos reach the rules by absolute path or symlink | none |

### 5.4 Product repositories (read-only grep over `livarava-*`, excluding `node_modules`, `.git`, `.next`, `reports`)

| File | Reference | Effect |
|---|---|---|
| `livarava-cli/AGENTS.md:44`, `livarava-cli-recent-tasks/AGENTS.md:44` | `~/livarava-instructions/commit.md` | **Already broken** (file moved in `cb5b96f`). Correct: `.../technology/commit.md`. Independent of this migration; product repo, not edited |
| `livarava-sparks/docs/v01/task-ui-package.md:72` | `/home/smart/livarava-instructions/technology/commit.md` | no break |
| `livarava-worktrees/sparks-block3/.github/copilot-instructions.md:3` | base folder `/home/smart/livarava-instructions/` | no break |
| `livarava-mail/.github/copilot-instructions.md`, `…/prompts/commit-message.prompt.md` | project-local `.github/instructions/commit.instructions.md` (file exists) | independent copy; unaffected, but a second commit canon that can drift |
| `livarava-community/AGENTS.md` | no instruction-path references | none |

Other repositories' `.vscode/settings.json` were covered only by the same grep and showed no matches. Workspace settings of repositories outside `~/livarava-*` were not inspected (unverified).

### 5.5 Git and concurrency

- `reports/` is untracked in this repository, so the reports move with no git action.
- Sibling worktree `~/livarava-instructions.worktrees/task-improve-global-docker-instructions-reposito` (branch `agents/task-improve-global-docker-instructions-reposito`, HEAD `0fa5e3c`) holds the **pre-`technology/` flat layout** with uncommitted changes (`M AGENTS.md`, `CHANGELOG.md`, `README.md`, `VERSION`, and `D` entries). Merging it after the migration will conflict on every moved file. It needs the Developer's decision before implementation (D-8).
- Moves must use `git mv` so `git log --follow` keeps history. Pure moves and content edits must be separate commits (sections 6.2 and 6.3).

## 6. INST.5 — Migration proposal

### 6.1 Defects already present (fix regardless of the migration; not fixed here)

| # | Defect | Evidence | Proposed fix |
|---|---|---|---|
| 1 | Codex reads root `AGENTS.md`, not `technology/AGENTS.md` | `readlink -f ~/.codex/AGENTS.md`; `README.md` "Editor integration" says otherwise | Correct README; decide D-3 |
| 2 | Copilot commit-message path stale | settings `.../instructions/commit.md`; `ls` no such file | Set to `.../technology/commit.md` |
| 3 | Dead link ×2 | `technology/README.md`, `technology/AGENTS.md` → `agent-workflow-rollout-template.md`; no such file in checkout, sibling worktree or history (`git log -S` finds only the commit that introduced the link) | D-5 |
| 4 | Dead link: root `README.md` → `./versioning.md` | file is `technology/versioning.md` | Re-point |
| 5 | Dead path in `livarava-cli*` AGENTS | `~/livarava-instructions/commit.md` | Product-repo change, Developer's call |
| 6 | `~/.claude/CLAUDE.md` stale | `privacy.instructions.md`; "127 KB" | Update with step C |
| 7 | `docker.md` has two H1s | lines 6 and 353 | Content pass after the move |

### 6.2 Complete old → new path map

| Old | New | Type |
|---|---|---|
| `technology/README.md` | `technology/README.md` | keep (index rewrite) |
| `technology/AGENTS.md` | `technology/AGENTS.md` | keep (D-3) |
| `technology/agent-workflow.md` | `technology/agent-workflow.md` | keep |
| `technology/commit.md` | `technology/commit.md` | keep |
| `technology/reports.md` | `technology/reports.md` | keep |
| `technology/versioning.md` | `technology/versioning.md` | keep |
| `technology/tests.md` | `technology/tests.md` | keep (§8 out, vocabulary in) |
| `technology/ports.md` | `technology/ports.md` | keep |
| `technology/privacy.md` | `technology/privacy.md` | keep |
| `technology/conventions.md` | `technology/backend/conventions.md` | move |
| `technology/docstring.md` | `technology/backend/docstring.md` | move |
| `technology/tests-backend.md` | `technology/backend/tests.md` | move + rename |
| `technology/analytics.md` | `technology/frontend/analytics.md` | move |
| `technology/api.md` | `technology/frontend/api.md` | move |
| `technology/assistant.md` | `technology/frontend/assistant.md` (then split → `technology/backend/assistant.md`) | move, later split |
| `technology/auth.md` | `technology/frontend/auth.md` | move |
| `technology/consent.md` | `technology/frontend/consent.md` | move |
| `technology/cookie.md` | `technology/frontend/cookie.md` | move |
| `technology/datetime.md` | `technology/frontend/datetime.md` (§4 → `backend/conventions.md`) | move, later split |
| `technology/docker.md` | `technology/frontend/docker.md` | move |
| `technology/favicon.md` | `technology/frontend/favicon.md` | move |
| `technology/footer.md` | `technology/frontend/footer.md` | move |
| `technology/frontend.md` | `technology/frontend/dependencies.md` | move + rename (D-7) |
| `technology/header.md` | `technology/frontend/header.md` | move |
| `technology/i18n.md` | `technology/frontend/i18n.md` | move |
| `technology/makefile.md` | `technology/frontend/makefile.md` | move |
| `technology/next.md` | `technology/frontend/next.md` | move |
| `technology/style.md` | `technology/frontend/style.md` | move |
| `technology/tests-frontend.md` | `technology/frontend/tests.md` | move + rename |
| *(new, future)* | `technology/frontend/architecture.md` | create after CTO approval of FA coverage |

Front matter is preserved on every move. `name:` is added to the 8 files lacking it only if the CTO wants it (D-10); adding a field is allowed, dropping one is not.

### 6.3 Order of work

Each step is one reviewable commit group. A step is complete only when its checks pass. The Developer owns staging and commits.

**Step 0 — Preconditions (no file changes)**
- CTO approves this map and answers D-1 to D-10.
- Resolve the sibling worktree (D-8).
- Record the baseline: `ls technology | wc -l` (29), link check output, `git status`.

**Step A — Pure moves (one commit; `git mv` only, no content edits)**
- Create `technology/backend/` and `technology/frontend/`; move the 20 files in 6.2.
- Check: `git status` shows 20 renames and nothing else; `git diff -M --stat` shows 0 content lines changed; `git log --follow` works on three sample files.
- Risk: between A and B the repository has dead stem and path references. Land A and B together or as adjacent commits on one branch.

**Step B — In-repository reference updates (same change set as A)**
1. `docker.md` → `technology/makefile.md` to `technology/frontend/makefile.md`; `ports.md:10` → `technology/frontend/docker.md`.
2. Stem references in prose, per the 5.1 matrix, to relative links.
3. `tests.md` file table: `backend/tests.md`, `frontend/tests.md`.
4. `technology/README.md`: add Backend and Frontend sections listing every file; fix or remove the rollout-template link (D-5).
5. `technology/AGENTS.md`: same link fix.
6. Root `README.md`: `./versioning.md` → `./technology/versioning.md`; correct the Codex and Copilot statements; describe the three-level layout.
- Checks: a link checker over all `*.md` reports 0 unresolved relative links except those listed as accepted; `grep -rnE '\b(tests-backend|tests-frontend)\.md' .` returns 0; the 3 entry points still resolve.

**Step C — Out-of-repository references (Developer or authorized task; not edited here)**
1. `~/.claude/CLAUDE.md`: path-qualified table, stale `privacy.instructions.md`, size figure.
2. `~/.vscode-server/data/User/settings.json`: commit path to `technology/commit.md`.
3. `livarava-cli/AGENTS.md:44`, `livarava-cli-recent-tasks/AGENTS.md:44` (product repos).
4. `~/.codex/AGENTS.md` target, only if D-3 chooses to change it.
- Checks: `readlink -f` and `ls` on every path named; open a new Claude Code, Codex and Copilot session each and ask which rule file it would read for a Python test, a `next.config.js` edit and a commit message (all **unverified until run**).

**Step D — Content changes (separate commits, each with its own review)**
1. `tests.md`: move §8 to `backend/tests.md`; add the verification vocabulary (4.5); add the pointer to the frontend mock rule.
2. `frontend/tests.md`: add the approved mock rule (4.4); add the runner-unavailable reporting rule.
3. `datetime.md` §4 → `backend/conventions.md`.
4. `assistant.md` server sections → `backend/assistant.md`; keep `applyTo` for `livarava/ai/chat/**/*.py` on the backend file only.
5. Normalise `docker.md` H1.
- Checks: each moved paragraph appears once in the repository (`grep -c` of a distinctive sentence = 1); `applyTo` of each new file matches its runtime.

**Step E — Frontend Architecture Canon (after CTO approval of FA coverage)**
- Create `technology/frontend/architecture.md`.
- Source: FA, with `livarava-business` and `livarava-sites` as primary references. FA.01–FA.16 are treated as proposed coverage pending CTO approval; none is active.
- Shared UI implementation stays in LivaRava UI (`livarava-ui`); the canon states adoption and boundary rules only, as FA K does ("UI = presentation/interaction; apps = routing, Redux, Api; Backend = authority").
- Note: the FA catalog numbers run FA-01…FA-22, while this task scopes FA.01–FA.16. FA-17 to FA-22 (aliases, shared UI package, copied shell, `.mjs` helpers, CSS helpers, initiative folders) are outside the stated coverage unless the CTO adds them. FA-17 already overlaps `frontend/next.md`; FA-20 touches `frontend/tests.md`.
- FA-03 (plural vs singular entity folders) is unresolved and must not be written as a rule until the CTO decides.

**Step F — Version and release (Developer)**
- `versioning.md` says MAJOR for changes that "require consuming projects to adapt". Consumers (`~/.claude/CLAUDE.md`, product AGENTS files) must adapt to new paths for 17+3 rules, so **MAJOR (3.0.0)** is the honest reading; MINOR is defensible only if every consumer is updated in Step C (D-1).
- Update `VERSION` and `CHANGELOG.md` together, tag `v<version>` after release commit, per `versioning.md`. Do not add `Bumped version to` unless `VERSION` changes in that commit.

### 6.4 Preserving on-demand loading

The migration must not turn the directory into an always-loaded bundle.

- Keep `~/.claude/CLAUDE.md`'s "read only what the task touches" model; the change is path names, not loading behaviour.
- `technology/README.md` stays a short index (target: under about 60 lines), not a rules digest.
- Do not add `@`-imports of any instruction file into any `CLAUDE.md` or `AGENTS.md`.
- The three entry points keep their inactive rollout blocks unchanged (they duplicate each other; drift risk exists today and is not changed here).
- Do not widen `applyTo` while moving. Tightening is a separate decision (D-9).

## 7. Verified findings, unavailable evidence

**Verified (source and host reads):**
1. 29 files, 270,070 bytes, in `technology/`; 27 carry `applyTo`; 8 lack `name`.
2. In-repo entry points link only to files that stay.
3. `~/.codex/AGENTS.md` resolves to the root `AGENTS.md`, contradicting `README.md`.
4. VS Code commit-message setting points to `/home/smart/instructions/commit.md`, which does not exist.
5. `agent-workflow-rollout-template.md` does not exist in the checkout, the sibling worktree, or history.
6. Root `README.md` links `./versioning.md`, which is in `technology/`.
7. `livarava-cli*` AGENTS files point to a stale `commit.md` path.
8. The approved frontend mock rule is absent from every `technology/` file.
9. `tests.md` §8 is Backend-specific.
10. Symlink chain `prompts → instructions → livarava-instructions` and the two `.instructions` project symlinks resolve.
11. No sync or distribution tooling found.
12. `docker.md` contains a second H1 at line 353.

**Unavailable or unverified:**
- Whether VS Code Copilot loads plain `*.md` files, and whether it recurses into subfolders (no editor session started). This is the largest open risk: if it does not, Copilot has been loading none of these rules since `93beb5b`, and the migration is neutral for it.
- Whether Claude Code or Codex honour any `applyTo` field (assumed advisory; not tested).
- Workspace settings and `.vscode` folders of repositories outside `~/livarava-*`.
- Remote `kariavka/livarava-instructions` state and any CI (no network or remote inspection).
- The existence of any other consumer of the flat paths (other users, other hosts, cloud sessions).
- Exact line boundaries of the `assistant.md` server sections (approximate; confirm at split time).
- Whether `commit.md` itself restates the `tests.md` §7 rule.
- All agent behaviour after a move; no test sessions run. Builds, tests, browser and runtime checks were out of scope and were not run.

## 8. Decisions for INST.6

| # | Decision | Recommendation |
|---|---|---|
| D-1 | Version bump for the reorganization | MAJOR 3.0.0, since consumers must adapt paths |
| D-2 | Adopt the 9 / 3 / 17 split in 6.2 | Approve as proposed |
| D-3 | `technology/AGENTS.md` (communication language, formatting) is not read by Codex. Merge into root `AGENTS.md`, repoint `~/.codex/AGENTS.md`, or leave | Merge the two rules into root `AGENTS.md`; keep `technology/AGENTS.md` as a short pointer or remove. One canon |
| D-4 | `docker.md` and `makefile.md` as Frontend, not Common | Frontend now; promote when a Backend container standard exists |
| D-5 | Missing `agent-workflow-rollout-template.md` | Remove the two links and mention the inline entry-point blocks; do not invent the file |
| D-6 | Split `assistant.md` and `datetime.md` now or after the move | After (Step D), as separate commits |
| D-7 | Rename `frontend.md` to `frontend/dependencies.md` | Rename |
| D-8 | Sibling worktree `agents/task-improve-global-docker-instructions-reposito` (old flat layout, uncommitted changes) | Developer to merge, rebase or discard before Step A |
| D-9 | Tighten overly broad `applyTo` (`tests-frontend`, `assistant`, `style`, `api`/`frontend` overlap) | Separate later task |
| D-10 | Add `name:` to the 8 files lacking it | Yes, with the Step D content pass |
| D-11 | Confirm wording and placement of the frontend mock rule (4.4) and the verification vocabulary (4.5) | Approve as drafted, or edit |
| D-12 | Keep `privacy.md` Common, defer a split | Yes |
| D-13 | Which FA items enter `architecture.md`; resolve FA-03 first | CTO decision; FA.01–FA.16 stay proposed until then |
| D-14 | Who updates `~/.claude/CLAUDE.md`, VS Code settings and `livarava-cli*` AGENTS (outside this repository) | Developer, as Step C |

Implementation starts only after the CTO answers D-1 to D-14.
