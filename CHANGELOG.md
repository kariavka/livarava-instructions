# Changelog

Release history of the shared instruction set, newest first. The version is
in the root `VERSION`; see `versioning.md`.

## Unreleased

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
