# Changelog

Release history of the shared instruction set, newest first. The version is
in the root `VERSION`; see `versioning.md`.

## Unreleased

- Added the Security Architecture Canon as section 6 of `conventions.md`
  (approved by the CTO on 2026-12-17): standard CRUD Security Actions are the
  default, authorization is centralized in `Security.can` and
  `Anonymous.can`, no action per attribute or status value, controllers do not
  duplicate rules, lifecycle belongs to models, and a specialized action needs
  an architectural justification and CTO approval. The checklist moved to
  section 7. `api.md` points to it. A compatible addition for the next MINOR
  release; consuming projects need no migration for existing code.
