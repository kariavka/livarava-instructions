# Changelog

Release history of the shared instruction set, newest first. The version is
in the root `VERSION`; see `versioning.md`.

## Unreleased

- Updated the draft agent workflow canon and task guidance with aligned
  feature, hotfix and release branch rules, Developer-owned Git operations,
  selective recovery, and inactive entry-point rollout templates pending
  approval.
- Finalized the development port registry with the Sparks allocation, explicit
  reservation/runtime evidence, application and infrastructure port
  separation, backend and Redis conflict notes, access/security status, and an
  update procedure.
- Consolidated the frontend deployment and Docker lifecycle standards with
  persistent Compose services, seven Make targets, stable naming, guarded
  cleanup, a nine-project compliance matrix, migration/verification guidance,
  and the canonical container-to-Backend host-gateway route. Updated the port
  registry with Sparks' active loopback allocation on 3013, the former 3012
  listener status, and current Nginx/Backend runtime evidence.

- Added the evidence-based “Best Implementation Wins” principle, shared
  component lifecycle, design governance, cross-product comparison and
  consolidation matrix, and review checklist. Removed permanent `livarava-www`
  reference priority from Header and Footer guidance.

## 2.0.0 — 2026-12-18

- Added the Security Architecture Canon as section 6 of `conventions.md`
  (approved by the CTO on 2026-12-17): standard CRUD Security Actions are the
  default, authorization is centralized in `Security.can` and
  `Anonymous.can`, no action per attribute or status value, controllers do not
  duplicate rules, lifecycle belongs to models, and a specialized action needs
  an architectural justification and CTO approval. The checklist moved to
  section 7. `api.md` points to it.
- Updated Strategy reporting guidance with morning and full-report modes,
  in-chat text fallback rules, verified-data handling, and a reusable
  placeholder-based dashboard template.
- Documented the API v2 read-only attribute behavior for Neo4j and PostgreSQL
  resources.
- Updated the root README link to the Strategy directory guide.
