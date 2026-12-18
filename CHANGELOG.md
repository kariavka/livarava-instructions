# Changelog

Release history of the shared instruction set, newest first. The version is
in the root `VERSION`; see `versioning.md`.

## Unreleased

- Finalized the development port registry with the Sparks allocation, explicit
  reservation/runtime evidence, application and infrastructure port
  separation, backend and Redis conflict notes, access/security status, and an
  update procedure.
- Reserved host TCP 3013 for a separate `livarava-sparks` development instance,
  now configured as a loopback-only host/container port; the prior 3012 runtime
  publication may remain until the old container is recreated.
- Established one frontend development deployment standard, with a canonical
  Compose/Dockerfile/Makefile/README pattern, a project compliance matrix, and
  per-project migration actions.
- Defined a persistent Docker Compose lifecycle with seven Makefile targets,
  stable project identity, guarded cleanup, legacy-container cutover guidance,
  and a container-ID verification checklist.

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
