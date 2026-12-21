---
title: Frontend Architecture Canon, First Edition: Task Report
date: 2026-12-21
created: 2026-12-21T01:41:47Z
updated: 2026-12-21T01:48:07Z
type: audit
scope: frontend-architecture-canon
project: livarava-instructions
agent: Claude Code (claude-sonnet-5-5)
branch: feature/sparks
status: complete-source-only
---

# Frontend Architecture Canon, First Edition: Task Report (FA.3)

Status: **READY FOR FINAL ACCEPTANCE** (FA.4 finalization applied; the first-edition text below is kept as decision history). Documentation only. Nothing is committed, pushed or activated.

## Summary

Created `technology/frontend/architecture.md`, a 17-section draft canon covering FA.01 to FA.16 (coverage map at the top of the file). Every rule carries a tag: **[CTO]** decided, **[E]** existing instruction, **[P]** newly proposed. The normative text names no product repository.

## Files

| File | Change |
|---|---|
| `technology/frontend/architecture.md` | New |
| `technology/README.md` | One index entry, marked "draft, not in force" |
| `reports/README.md` | Index row for this report |
| `reports/2026-12-21_014147_audit_frontend-architecture-canon.md` | This report |

No other file was touched. Before the task the working tree was clean (the instruction migration was already committed).

## Decisions applied (CTO)

Product independence; singular entity directories; no feature directories as catch-all containers; shared-UI candidate rule without automatic components; six-owner boundary table; scope protection (protected set, explicit widening); frontend tests never touch real Backend resources; source-level analysis not reported as runtime or visual; one canon; living document, mandatory only after approval.

## Existing requirements preserved (referenced, not restated)

Best Implementation Wins and component lifecycle, Bootstrap first, stylesheet ownership (`style.md`); request object, paging, retired layers (`api.md`); aliases and dev origins (`next.md`); dependencies; auth, i18n, dates, privacy; verification terms and isolation rule (`tests.md`, `frontend/tests.md`); report convention.

## Newly proposed (all [P], guidance until approved)

Role-name table for entity components; sub-feature and cross-entity rules; four-layer layout (shell, page, section, resource); route and URL-state rules; Redux for shared state and a stale-response key; one adapter per project with a single error shape; pure data helpers in `lib/`; `components/common/` as holding place for shared-UI candidates; token-sharing and no-theme-fork style rules; architecture compliance checklist; incremental migration rules.

## Unresolved (CTO review, canon section 17)

| ID | Question |
|---|---|
| U-1 | Approve; widen `applyTo`; index in entry points |
| U-2 | List-page frame: UI section component or shared card style |
| U-3 | Redux mandatory for collections; local fetch limits for pickers |
| U-4 | Dynamic segment naming scope |
| U-5 | Home for shared non-visual helpers (UI package is presentation only) |
| U-6 | `.mjs` helpers in `lib/`; conflicts with the PascalCase `.js` wording in `frontend/tests.md` |
| U-7 | Timing of migrating plural and initiative-named directories |
| U-8 | Pages Router as long-term baseline |

## Verification

| Check | Result |
|---|---|
| Coverage FA.01 to FA.16 | All 16 mapped to sections (table in the file) |
| Product names in normative text | grep for product names: 0 in rules. One evidence row links the research report by path |
| Internal links | 0 broken relative links in the new file |
| `git diff --check` | Clean |
| Duplication with existing instructions | Manual read-through against `style.md`, `api.md`, `tests.md`; shared topics link instead of restating |
| Unrelated working-tree changes | None existed; none touched |
| Not performed | No lint or build (documentation only); no review by another reader; no runtime or editor loading test; `applyTo` inactivity assumed from the glob, not observed |

## Known limitations

- Rules rest on the source-only research reports; no runtime evidence.
- `style.md` still names two products as comparison candidates; not edited (out of scope), possible Product Independence follow-up.
- `frontend/tests.md` §1 wording on `lib/` file names conflicts with U-6.
- The canon's `applyTo` matches only itself, so it is not loaded until U-1 is decided.

## Commit readiness

Ready for review. Suggested scope for one commit: the new canon, the index entry, and the two report files. Staging and commit remain with the Developer.

---

# FA.4 finalization (decision history, appended)

## Approved decisions implemented

| ID | Decision | Where in the canon |
|---|---|---|
| U-1 | Activate after final acceptance and verified agent instruction loading | Status table, intro, section 17 "Activation" (4 ordered steps). `applyTo` left inactive |
| U-2 | Shared LivaRava UI components including Section, no parallel page frames | Section 6 rule 2 (gap recorded, one labelled interim frame until a verified component exists) |
| U-3 | Redux for shared resource and collection state; one-off lookups local | Section 8 rules 2 and 3 |
| U-4 | Entity-specific dynamic parameter names where nesting needs them | Section 7 rule 3 (retagged CTO) |
| U-5 | Helpers stay in `lib/`; record consolidation candidates; no new package | Section 10 rule 6, section 17 follow-ups |
| U-6 | PascalCase `.js` and `.mjs` in `lib/`; align tests | Section 4 table; `frontend/tests.md` §1 gained one bullet and keeps its other text |
| U-7 | Incremental, explicitly scoped adoption, no mass migration | Section 16 rule 4 |
| U-8 | Pages Router baseline until a separate CTO decision | Section 2 |

## Approved corrections implemented

| ID | Correction | Change |
|---|---|---|
| C.01 | Reuse First | Principle 2 and section 12 rules 4 and 7: verified canonical UI component has priority; no new or preserved local duplicates |
| C.02 | Shared by Default | Principle 9 rewritten as a consolidation candidate, not an automatic component |
| C.03 | Entities vs presentation models | Section 3 intro and new rule 8; frontend neither invents authoritative entities nor duplicates Backend rules |
| C.04 | Cross-entity composition | Section 3 rule 6 rewritten; the earlier "never imports from another entity" restriction was removed; circular dependency, duplicated markup and wrong ownership are the prohibited outcomes |
| C.05 | Provenance | Tags redefined as CTO, E, N, N (practice); all 115 tags reviewed. Observed patterns (role names, Redux pair naming, URL list state, component file naming form) are no longer tagged as existing requirements. Mixed tags split by clause |
| C.06 | Product independence | Product-bearing examples replaced (`spark`, `SparkQuery`); follow-up for `style.md` and other instructions recorded in section 17, not executed |

Tag totals after review: 40 CTO, 2 CTO+E, 21 E, 46 N, 6 N (practice); 0 old `[P]` tags.

## Resolved and removed

The "Unresolved questions" table (U-1 to U-8) is removed from the canon. Section 17 states that none is open. The questions and their proposed defaults stay in the first-edition part of this report.

## Files modified in FA.4

`technology/frontend/architecture.md`; `technology/frontend/tests.md` (one added bullet in §1 on `lib/` module extensions, applyTo untouched); `technology/README.md` (index annotation changed to "finalized for acceptance, not in force"); this report.

## Verification (FA.4)

| Check | Result |
|---|---|
| Eight decisions present | Yes, table above |
| Six corrections addressed | Yes, table above |
| Open architectural questions | None; none newly discovered |
| Architecture vs testing consistency | Section 4 `.js`/`.mjs` matches `frontend/tests.md` §1; section 15 delegates to `tests.md` and `frontend/tests.md` |
| Product independence | grep for the product names and repository names in the canon: 0. The word "Business" appears only as "business rules" |
| Internal links | 0 broken relative links in the canon; all "section N" references point at existing sections 1 to 17 |
| Provenance | `grep '\[P'`: 0; tag totals above |
| `git diff --check` | Clean |
| Unrelated changes | Working tree holds only this task's files: `reports/README.md`, `technology/README.md`, `technology/frontend/tests.md`, the canon, this report |
| Not performed | No review by another reader; no editor, Claude Code, Codex or Copilot loading test (required by U-1 before activation); `applyTo` inertness inferred from the glob |

## Remaining limitations

- Activation steps 2 to 4 are open by design and belong to the Developer after acceptance.
- `frontend/tests.md` still names product paths in an example (`components/mail/...`), and `style.md` still names products; both are covered by the recorded follow-up, not changed here.
- The canon's `applyTo` pattern means it will not appear in any agent loading test until step 3.

## Commit readiness

Ready for final acceptance. Suggested single commit: the canon, the `tests.md` bullet, the README annotation, and the two report files. Staging and commit remain with the Developer.
