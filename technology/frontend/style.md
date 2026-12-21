---
name: LivaRava Design System Canon and Style Rules
description: "Use when auditing or evolving shared components and design patterns across LivaRava products, or refactoring SCSS/CSS, stylesheet ownership, and styled-components."
applyTo: "**/*.{js,jsx,ts,tsx,scss,css,package.json,package-lock.json,yarn.lock,pnpm-lock.yaml}"
---
# Design System Canon and Style Guidelines

## Scope and intent

- Preserve current visual design and behavior unless the user explicitly asks to change it.
- Adapt to the target project's existing architecture; do not copy another project blindly.
- Avoid unrelated edits and do not overwrite user changes.

## Bootstrap first

These projects ship Bootstrap 5.3. A custom class is what you write when
Bootstrap has nothing to say, not the first thing you reach for.

- Express layout, spacing, colour, typography, borders, display and alignment
  with Bootstrap utilities in the markup: `d-flex`, `flex-column`,
  `align-items-center`, `justify-content-center`, `text-center`, `gap-3`,
  `mb-3`, `p-4`, `small`, `fs-5`, `fw-bold`, `text-uppercase`, `text-muted`,
  `text-success`, `font-monospace`, `text-break`, `rounded`, `bg-light`,
  `w-100`, `h-100`, `flex-fill`.
- Look for a Bootstrap **component** before building the behaviour by hand.
  `modal-dialog-scrollable` gives a modal a fixed body that scrolls;
  `ProgressBar` with `animated` gives a striped indeterminate bar;
  `form-control-sm` sizes a field. A hand-rolled equivalent is a defect, not a
  style choice.
- Write a custom class only for what no utility expresses: a value outside the
  scale (a 100px glyph), a keyframe animation, a dimension reserved so the
  layout cannot shift, or a selector that has to reach an element you do not
  render (a third-party toggle, an injected `svg`).
- Never wrap utilities in a custom class to rename them. A class whose body is
  `display: flex; align-items: center; gap: 0.4rem` is three utilities spelled
  twice, and the markup no longer says what it does.
- Prefer a nonbreaking space or an always-rendered element over a custom
  reserved height, where that is enough to stop a layout shift.
- Name what survives after the component it belongs to, keep it in the
  stylesheet that owns that component, and put a comment on it saying which
  utility was missing. That comment is what stops the next reader from adding
  a second one.
- When reporting the work, give the number of custom classes added and
  removed. "Replaced 13 custom classes with Bootstrap utilities, 4 remain"
  is the claim; "cleaned up the styles" is not.

## Discovery before edits

- Inventory stylesheets, app entry points, and all style imports.
- Trace major pages/components to map selectors to real usage.
- Identify duplicated selectors/declarations, stale rules, misplaced rules, and durable inline styles that belong in stylesheets.
- Search every applicable LivaRava product for functionally equivalent components and design patterns before choosing a reference or starting a new implementation. No product has permanent priority as a design reference; a canonical implementation may come from any product.
- Compare the implementations using observed evidence for functionality, usability, visual quality, simplicity, reusability, maintainability, performance, responsiveness, accessibility, and reliability. Record constraints and tradeoffs; do not assume that one product's version is strongest because it is already called canonical.
- Combine complementary strengths when that produces a simpler, more reusable and maintainable canonical result. Reuse an existing canonical component when suitable; do not create a parallel implementation.

## Best Implementation Wins

When equivalent components or patterns differ across products, select the strongest implementation from the cross-product comparison, regardless of origin. Establish one canonical implementation and record its owner, source location, supported use cases, extension points, and evidence for selection.

- Consolidate reusable behavior and presentation into the shared component library when an appropriate shared library exists. If it does not, document the canonical component's central ownership and the proposed shared-library destination as an audit finding; do not create a second product implementation as a substitute.
- Adopt the canonical component across applicable products. Express legitimate product differences through configuration, composition, or documented extension points rather than copied components.
- Gradually deprecate redundant implementations after consumers have migrated. Identify affected products, compatibility constraints, migration steps, and a removal condition; do not delete a variant before its behavior and consumers are accounted for.
- Maintain and evolve the canonical implementation centrally. Reopen the comparison when materially different evidence, requirements, or platform constraints arise; product origin alone is not a reason to retain or reject an implementation.

## Component lifecycle and design governance

Use this lifecycle for shared or duplicated components:

1. **Discover** implementations and consumers across all applicable products.
2. **Compare** behavior and quality against the criteria above, with evidence and product constraints.
3. **Select** one canonical implementation; combine strengths only where the result remains coherent.
4. **Consolidate** shared responsibilities in the shared component library and define supported configuration or composition points.
5. **Adopt** the canonical implementation across applicable products, documenting justified exceptions.
6. **Deprecate** redundant versions with a staged migration and explicit removal condition.
7. **Maintain** the canonical implementation centrally and update its usage and extension guidance.

Design reviews must not designate a permanent reference product. They must explain the evidence behind the current canonical choice, account for product-specific requirements, and record any exception or deferred consolidation. A new component is justified only when discovery shows no suitable canonical component or a documented constraint makes extension impractical.

## Cross-product audit deliverables

For a design-system audit involving duplicated components or patterns, include a comparison and consolidation matrix. Use one row per implementation and include:

| Product and component | Location and consumers | Functionality and constraints | Quality evidence (usability, visual quality, simplicity, reuse, maintenance, performance, responsiveness, accessibility, reliability) | Strengths and gaps | Decision and rationale | Canonical/shared-library target | Adoption or variant plan | Deprecation and migration condition |
|---|---|---|---|---|---|---|---|---|

Support ratings with concrete observations, checks, or user-facing behavior; do not use unsupported scores. The audit summary must identify the selected canonical implementation, complementary strengths retained, affected products, justified product-specific variations, migration sequence, and central owner. Mark criteria as not assessed when evidence is unavailable.

## File ownership and structure

- Prefer this ownership model (or equivalent existing structure):
  - `globals.scss`: app-wide global styles and global fixes.
  - `livarava.scss`: project-wide styles.
  - `header.scss`: header-only styles.
  - `footer.scss`: footer-only styles.
  - `mail.scss` or `<subproject>.scss`: subproject/component-specific styles.
- Put each rule in the file that owns it.
- Keep shared styles project-neutral; use project-specific selectors only for truly project-specific behavior.
- Import each stylesheet once from the proper app entry point, in cascade-safe order.
- After moving rules, remove stale/duplicate/conflicting declarations and do not leave copies behind.

## Reuse and migration policy

- Reuse the selected canonical component or pattern from any LivaRava product before inventing a new one. `livarava-www` and `livarava-mail` are candidates for comparison, not privileged references.
- Validate compatibility of reused patterns (dependencies, routing, data assumptions, responsiveness, accessibility) before adoption, and preserve explicit product-specific behavior through documented extension points.
- When Footer implementations differ, compare them across applicable products and adopt the strongest evidenced grouping and presentation while preserving each product's required links, data, and behavior.

## styled-components and inline styles

- Replace `styled-components` with SCSS ownership-based styles wherever safe.
- Keep `styled-components` only where removal would be unsafe or would materially degrade dynamic styling/theming.
- Move durable presentation inline styles into owning stylesheets when behavior can be preserved.
- If `styled-components` usage drops to zero, remove it from `package.json` and update lockfiles.

## Dependency updates (style-related)

- Review style-related dependency versions when needed.
- Update only compatible versions that fit runtime/framework constraints.
- Do not perform risky blind major upgrades; report packages that must remain pinned and why.

## Validation checklist

- Confirm style ownership is correct and imports are not duplicated.
- Confirm no stale/conflicting declarations remain.
- Search all applicable products for equivalent components/patterns and record the comparison evidence before selecting a canonical implementation.
- Confirm the selected implementation wins on the reviewed criteria, irrespective of product origin; document unassessed criteria and justified exceptions.
- Confirm reusable behavior is consolidated in the shared component library where appropriate, and product differences use configuration, composition, or documented extension points.
- Confirm affected products have an adoption plan, redundant versions have a staged deprecation/removal condition, and the canonical implementation has a central owner.
- Include the cross-product comparison and consolidation matrix in audit deliverables.
- Verify representative pages/components across relevant breakpoints and touched interactive states.
- Run applicable diagnostics/lint/tests/build for the repository.
- Report changed files, deviations, remaining `styled-components` (if any), and checks not executed.
