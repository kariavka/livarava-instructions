---
name: LivaRava Frontend Architecture Canon
description: "Use when deciding where a frontend component, route, state module, API helper, data helper or style belongs, when creating or reorganizing an entity, layout or shared component, or when reviewing whether a change stays inside its scope. Finalized for CTO acceptance; not in force."
applyTo: "**/technology/frontend/architecture.md"
---
# Frontend Architecture Canon

| Field | Value |
|---|---|
| Status | **Finalized for CTO acceptance. Not in force**; activation follows acceptance and verified agent instruction loading |
| Edition | First edition, finalized after CTO review |
| Date | 2026-12-21 |
| Owner | CTO |
| Scope | All LivaRava frontend projects (Next.js, React, Bootstrap) |
| Evidence | [`reports/2026-12-21_005515_audit_frontend-architecture.md`](../../reports/2026-12-21_005515_audit_frontend-architecture.md) and the second research report it cites |

This canon is not in force. Its `applyTo` matches this file alone, so no editor
or agent loads it automatically, and it is not listed in any agent entry point.
It is activated only after the CTO's final acceptance and a successful check
that each agent loads it on demand (section 17, activation).

It states product-independent rules. It names no product as an authority or
reference implementation; the evidence behind each rule lives in research
reports, which are evidence and not instructions.

## How to read this document

Every rule carries a provenance tag.

| Tag | Meaning |
|---|---|
| **[CTO]** | Decision approved by the CTO for this canon, including the review decisions and corrections applied to this edition |
| **[E]** | Requirement that already exists in another canonical instruction; this canon links to it and does not restate it |
| **[N]** | New architectural convention. It becomes mandatory on final acceptance of this canon |
| **[N, practice]** | New convention that codifies an implementation pattern observed in several frontends. The pattern was not a canonical requirement before this canon |

A tag covers the clause it follows. A rule with two tags names the part each
covers. Evidence for a convention is in the research reports, not in this file.

All architectural questions raised in review are decided; section 17 records activation and follow-ups.

Coverage map (the section numbers are this document's own):

| Required area | Section | Required area | Section |
|---|---|---|---|
| FA.01 Principles | 1 | FA.09 API integration | 9 |
| FA.02 Project structure | 2 | FA.10 Data preparation | 10 |
| FA.03 Entity-oriented architecture | 3 | FA.11 Shared UI integration | 11 (owners), 12 |
| FA.04 Naming | 4 | FA.12 Styles and theming | 13 |
| FA.05 Component responsibilities | 5 | FA.13 Scope protection | 14 |
| FA.06 Application layout | 6 | FA.14 Verification | 15 |
| FA.07 Pages and routing | 7 | FA.15 Migration | 16 |
| FA.08 State management | 8 | FA.16 Governance | 17 |

## Relation to other instructions

This is the single architectural canon for frontends. It extends the common
instructions and does not duplicate them.

| Topic | Owner |
|---|---|
| Design reuse, "Best Implementation Wins", component lifecycle, Bootstrap first, stylesheet ownership | [`style.md`](./style.md) |
| API client, request lifecycle, paging contract | [`api.md`](./api.md) |
| Dependencies, ESLint and TypeScript pins | [`dependencies.md`](./dependencies.md) |
| `next.config`, aliases, development origins | [`next.md`](./next.md) |
| Header and footer | [`header.md`](./header.md), [`footer.md`](./footer.md) |
| Authentication, locales, dates | [`auth.md`](./auth.md), [`i18n.md`](./i18n.md), [`../datetime.md`](../datetime.md) |
| Consent, cookies, privacy | [`consent.md`](./consent.md), [`cookie.md`](./cookie.md), [`../privacy.md`](../privacy.md) |
| Ports, containers, Make targets | [`../ports.md`](../ports.md), [`../docker.md`](../docker.md), [`../makefile.md`](../makefile.md) |
| Testing and verification terms | [`../tests.md`](../tests.md), [`tests.md`](./tests.md) |
| Backend data model, authorization, API contract | [`../backend/conventions.md`](../backend/conventions.md) |

Where a topic has an owner above, this canon states only where it sits in the
architecture. There is no second canon: a Backend Architecture Canon, if
written, covers the Backend and does not restate this one.

## 1. Architectural principles (FA.01)

Each principle is a decision rule used in review. They are **[CTO]** unless
marked otherwise.

1. **Simplify First.** Choose the simplest structure that satisfies the
   responsibility. Do not add a layer, folder, hook, wrapper or abstraction
   for a case that does not exist yet.
2. **Reuse First.** Before writing a component, search for an existing one in
   the project, then in LivaRava UI, then in other products. A verified
   canonical LivaRava UI component takes priority over an equivalent local
   implementation. Do not introduce, or keep, a local duplicate when a
   suitable shared implementation exists.
3. **Single Source of Truth.** Every rule, value, component and piece of data
   has one owner. A copy is a defect, whether it is a component, a style rule,
   a request builder or a constant.
4. **Separation of Concerns.** Presentation, composition, state, API
   integration, data preparation and domain rules live in different places
   (sections 6, 9 and 10).
5. **Entity-Oriented Architecture.** Domain components are organized by the
   entity they present (section 4).
6. **Architecture Consistency.** A new frontend follows the same structure as
   the others. A deviation is justified in writing, in the change that
   introduces it.
7. **Product Independence.** A rule is judged by the architecture it serves,
   not by the product it came from. No product is a permanent reference.
8. **Evidence-Based Architecture.** A rule or a consolidation choice rests on
   observed evidence, such as a comparison across implementations, a defect or
   a measurement. Preference alone is not evidence.
9. **Shared by Default.** A pattern that recurs across products is a direct
   consolidation candidate. It is not an automatic requirement to create a new
   shared component: consolidation follows the actual responsibilities, the
   evidence and the reuse (section 12).
10. **Best Implementation Wins.** When equivalent implementations differ, the
    strongest on the evidence becomes the canonical one, whichever product it
    came from. The comparison and lifecycle are defined in [`style.md`](./style.md) **[E]**.
11. **Scope Protection.** A change stays inside the scope of its task and does
    not alter shared shells, navigation, global layouts or styles
    incidentally (section 14).
12. **Continuous Consolidation.** Each change leaves duplication no greater
    than it found, and removes some where it is cheap to do so (section 16).
13. **Continuous Architecture Evolution.** This canon changes by evidence and
    approval, and does not demand immediate migration of every project
    (sections 16 and 17).

Priority when principles pull apart: Scope Protection and Single Source of
Truth over Reuse First over convenience **[N]**.

## 2. Project structure (FA.02)

The canonical Next.js (Pages Router) project layout. Names are fixed; an
equivalent structure that already exists is kept until section 16 moves it.
Next.js Pages Router is the architectural baseline until a separate CTO
decision changes it **[CTO]**.

```text
components/
  common/            shell and cross-entity parts: wrapper, header, footer,
                     breadcrumb, pagination, layout
  input/             form controls and pickers that belong to no entity
  <entity>/          one directory per entity, singular (section 4)
  <concern>/         cross-cutting concerns with their own instruction,
                     such as consent or assistant
pages/               routes only (section 7)
lib/                 Api.js, Model.js and other non-visual modules (section 10)
redux/
  actions/           <entity>.js and <entities>.js
  reducers/
  types.js
  store.js
styles/              stylesheets by ownership (section 13)
locales/             translations, per i18n.md
public/
tests/               suites, per tests.md
```

Responsibilities:

| Directory | Holds | Does not hold |
|---|---|---|
| `components/common/` | The shell and parts used by several entities | Entity-specific components |
| `components/input/` | Controls that bind to no entity | Entity pickers (they live with the entity, section 4) |
| `components/<entity>/` | Everything that presents one entity | Other entities, shared layouts, API helpers |
| `pages/` | Route files that compose components | Presentation markup beyond composition, data transformation |
| `lib/` | Pure helpers, the API adapter, models, formatters | React components |
| `redux/` | State for entities and collections | Presentation logic |

The project root also keeps `Dockerfile`, `docker-compose.yml`, `Makefile`,
`next.config.js` and `eslint.config.*`, governed by the instructions listed
above **[E]**. Path aliases are used where [`next.md`](./next.md) requires them
**[E]**.

## 3. Entity-oriented architecture (FA.03)

An **entity** is a domain object the application presents: a post, a lead, a
user, a spark. Entities are Backend domain entities. The frontend does not
invent authoritative domain entities and does not duplicate Backend business
rules **[CTO]**. It may define **presentation models**: view-ready structures
derived from one or more entities for display (rule 8).

Rules:

1. Every domain-specific component belongs to exactly one entity and lives in
   that entity's directory **[CTO]**.
2. An entity directory contains only components that present that entity or
   its sub-features **[CTO]**.
3. A directory named for a feature, product initiative or screen is not an
   entity directory. It must not become a container for unrelated components,
   shared layouts, API helpers or other entities **[CTO]**.
4. A component that serves several entities is not entity-specific. It moves
   to `components/common/` or to LivaRava UI (section 12) **[N]**.
5. **Sub-features.** A part of an entity that has its own components and
   helpers, such as a scoring panel or a tabbed detail, lives in a
   sub-directory of the entity directory **[N]**.
6. **Entity relations.** Components of different entities may be composed
   where the entities' relationship requires it, such as a comment list inside
   a post page **[CTO]**. The component stays in its own entity directory and
   is imported, not copied. Composition must not create a circular dependency
   between entity directories, duplicate another entity's markup, or move a
   component to a directory that does not own it. When two entities need each
   other, move the shared part to `components/common/`. No rule forbids a
   legitimate import between entity directories **[CTO]**.
7. Redux modules, API request helpers and data helpers follow the same
   entity names as the component directory (sections 8 to 10) **[N]**.
8. **Presentation models.** A presentation model is a frontend-only structure
   derived from Backend data for display, such as a grouped timeline or a
   summary card. It is built by a data helper (section 10), named for its
   role, and never treated as a source of truth. It is not an entity, has no
   directory of its own, and holds no rule the Backend owns **[CTO]**.

## 4. Naming conventions (FA.04)

| Item | Convention | Example |
|---|---|---|
| Entity component directory | Singular, lowercase **[CTO]** | `components/post/`, `components/user/` |
| Component file | PascalCase `<Entity><Role>.js`, singular entity. PascalCase files are required by [`tests.md`](./tests.md) **[E]**; the `<Entity><Role>` form is **[N, practice]** | `PostList.js`, `LeadStatus.js` |
| Non-visual module | PascalCase `.js` or `.mjs` in `lib/` **[CTO]** | `lib/Api.js`, `lib/DateTime.js` |
| Node-testable helper | PascalCase `.mjs` where it must run directly under Node **[CTO]** | `lib/PostQuery.mjs` |
| Route directory | Lowercase collection name (the URL segment) | `pages/posts/` |
| Redux module | `<entity>.js` for one resource, `<entities>.js` for a collection **[N, practice]** | `redux/actions/post.js`, `posts.js` |
| Stylesheet | Lowercase, named for its owner (section 13) | `styles/header.scss` |

Standard role names, used for every entity **[N, practice]**:

| Role | Name | Role | Name |
|---|---|---|---|
| Collection | `<Entity>List` | Loading placeholder | `<Entity>ListPlaceholder`, `<Entity>ItemPlaceholder` |
| Collection row | `<Entity>ListItem` | Picker | `<Entity>Select` |
| Grid | `<Entity>Grid`, `<Entity>GridItem` | Status | `<Entity>Status` |
| Single resource view | `<Entity>`, `<Entity>Item` or `<Entity>Detail` | Form | `<Entity>Form`, `<Entity>FormModal` |
| Action menu | `<Entity>ActionMenu`, only if it differs from the shared one | Filter | `<Entity>Filter` |

Rules:

- A file name states the entity and the role. It does not state the product
  or the screen it was first written for **[N]**.
- Singular directories, plural routes and collection modules are deliberate:
  a directory holds one entity **[CTO]**; a URL names a collection **[N, practice]**.
- A new file follows the convention of its directory. Renaming existing
  directories is governed by section 16, not done as a side effect.

## 5. Component responsibilities (FA.05)

A component has one primary responsibility. Split a file when it carries more
than one, and not before.

| Responsibility | Does | Does not |
|---|---|---|
| **Presentation** | Renders props. Owns markup and styling classes | Fetch data, read the store, decide permissions |
| **Composition** | Assembles presentation components for one use, passes props, wires events | Contain the markup of its parts or transform raw API data |
| **Data preparation** | Turns API data into view-ready values (section 10) | Render |
| **State and request** | Reads and writes shared state, starts requests (section 8) | Render complex markup |
| **Domain rule** | Frontend-only rules, such as a form's validation messages | Authorize or duplicate a Backend rule (section 9) |

Rules:

1. Presentation components receive data and callbacks through props. They are
   the unit eligible for LivaRava UI **[N]**.
2. A list, a row, a grid item and a placeholder are separate components when
   each has its own markup and consumers. One file holding all of them is a
   signal to split **[N]**.
3. A page composes. It does not restate a row's markup or a request body
   **[N]**.
4. Do not split into more files than responsibilities require. A single
   component with one responsibility stays one file, however long it is
   **[CTO]**.
5. A control that behaves identically for several entities, such as a
   visibility menu, a featured toggle or a filter panel, is written once and
   configured by props. Entity-specific wrappers exist only when behaviour
   really differs **[N]**.

## 6. Application layout (FA.06)

Layout has four layers. A change belongs to exactly one.

| Layer | Examples | Owner |
|---|---|---|
| **Shell** | Application wrapper, header, footer, authentication wrapper, back-office layout | `components/common/`, [`header.md`](./header.md), [`footer.md`](./footer.md) |
| **Page** | Route file, breadcrumb, page frame, toolbar | `pages/` with `components/common/` |
| **Section** | A titled region of a page: a list, a filter bar, a detail tab | The entity directory, or a common section component |
| **Resource** | The components that present one entity | `components/<entity>/` |

Rules:

1. Shell parts are shared by all pages of an application and changed only by
   a task that names the shell **[N]** (section 14).
2. A page wraps its content in the shell wrapper and uses the shared LivaRava
   UI components, including Section, according to their defined
   responsibilities. A page does not implement a parallel page frame, and a
   frame is not rewritten per page **[CTO]**. Until a verified shared
   component covers a need, the gap is recorded (section 12) and a single
   labelled interim frame in `components/common/` is used.
3. An entity page composes sections and resource components. A section may be
   reused across pages, such as the same list in a page and a detail tab.
4. A layout used by several route groups, such as a back-office frame, is a
   shell component in `components/common/`, never in an entity or feature
   directory **[CTO]**.
5. Access gates, feature flags and loading wrappers that apply to a whole
   route group are shell components. They present state the Backend decides
   (section 9).

## 7. Pages and routing (FA.07)

1. A route file composes components. It may fetch through the state layer
   (section 8) and read route parameters; it holds no markup that belongs to
   an entity **[N]**.
2. Collection routes use the plural collection name as the URL segment:
   `pages/<collection>/index.js` for the list and `pages/<collection>/[id].js`
   for one resource **[N]**.
3. Nested resources nest in the route tree. Two dynamic segments on one path
   must have different names, taken from the entity (`[pid]` under `[sid]`)
   **[CTO]**.
4. The URL is the source of truth for list state a user can share or reload:
   page number, filters and sort order. View-only state such as grid or list
   mode may be local **[N, practice]**.
5. A route that a base path serves keeps links and assets relative to that
   base path as set by [`next.md`](./next.md) and [`../ports.md`](../ports.md)
   **[E]**.
6. Navigation lists and breadcrumbs are shell or common components fed with
   data. A page does not hand-build navigation markup **[N]**.
7. A resource page handles four states explicitly: loading (placeholder),
   empty, error, and loaded. Loading uses the entity placeholder component
   **[N]**.

## 8. State management (FA.08)

1. **Local state first.** State used by one component, such as an open menu or
   an input draft, stays in that component **[CTO]**.
2. **Shared state through the store.** Shared resource and collection state
   uses Redux, with the action and reducer pair named in section 4 **[CTO]**.
3. **One-off lookups stay local.** A picker or a single lookup whose result is
   used by one control and is not shared fetches through the API adapter and
   keeps its result in component state **[CTO]**.
4. **Request lifecycle.** Every asynchronous load exposes `loading`, `error`
   and data, and is cancellable through the `signal` of the request object
   defined in [`api.md`](./api.md) **[E]**.
5. **Stale responses.** A collection request carries a key describing its
   query. A response whose key no longer matches the current query is
   discarded, so a slow earlier response cannot overwrite a newer one **[N]**.
6. State holds data as the API returned it or as prepared once by a data
   helper (section 10). Components do not each re-derive the same values.
7. The store never becomes an authorization source. A permission shown in the
   interface comes from the Backend response (section 9).
8. A frontend that serves only static content may omit Redux. This is a
   justified exception, recorded in the project **[N]**.

## 9. API integration (FA.09)

The API client, request object and paging contract are defined in
[`api.md`](./api.md) **[E]**. This section adds the architectural boundaries.

1. **One adapter per project.** All HTTP calls go through the project's API
   adapter in `lib/`. Components and pages do not call `fetch` directly
   **[E]** for the adapter, **[N]** for the boundary.
2. **The contract wins.** The Backend contract (JSON:API v2, per
   [`../backend/conventions.md`](../backend/conventions.md) and the per-surface
   contracts it names) is authoritative. When a client disagrees, the client
   is corrected **[E]**.
3. **Backend authority.** Authorization, status transitions, calculated values
   and business rules belong to the Backend. The frontend may hide or disable
   a control for presentation, and must not decide or recompute what the
   Backend owns. Unauthorized responses are shown, not worked around **[CTO]**.
4. **Errors.** The adapter turns an invalid or failed response into one error
   shape. Components show that shape; they do not parse status codes or raw
   error bodies **[N]**.
5. **Paging.** Listings page with the contract's parameters and read its
   metadata; a client does not invent another form **[E]**.
6. **Read-only attributes.** The client does not add per-attribute checks the
   Backend already applies **[E]**.
7. **Sessions.** Session handling stays in the authentication module defined
   by [`auth.md`](./auth.md); no component reads storage for tokens **[E]**.
8. **Retired patterns.** Compatibility layers that `api.md` retires are not
   added to new code, and are removed from existing code under section 16
   **[E]**.

## 10. Data preparation (FA.10)

Data preparation is the step between an API response and a presentation
component.

| Task | Rule |
|---|---|
| Parsing JSON:API documents | One generic helper per project turns resource documents into plain objects. Components do not walk `data`, `included` and `relationships` themselves **[N]** |
| Serialization | Request bodies are built by one function per request kind, not inline in components **[N]** |
| Normalization | Convert once, at the boundary: dates through the date module, identifiers, optional values **[E: dates in [`../datetime.md`](../datetime.md)]** |
| Presentation helpers | Labels, ordering, grouping and formatting are pure functions in `lib/` |
| Query building | A function maps UI filters to API query parameters; the URL state (section 7) and the request use it **[N]** |

Rules:

1. Helpers are pure: same input, same output, no network, no store, no DOM
   **[N]**.
2. They live in `lib/`, named for the entity or concern, and are testable
   without rendering **[N]**.
3. A helper filters or sorts client-side only when the data set is complete
   and static. It never replaces a Backend filter for paged data **[N]**.
4. A value the Backend calculates, such as a score or a demand figure, is
   displayed. The frontend does not calculate it **[N]**.
5. A helper does not format user-facing text in a language. Text comes from
   the locale mechanism ([`i18n.md`](./i18n.md)) **[N]**.
6. Non-visual helpers stay in the project's `lib/`. A helper that several
   products implement is recorded as a consolidation candidate in a research
   report (section 17). No shared package is introduced for it at this stage
   **[CTO]**.

## 11. Component and shared-code boundaries

This section is where responsibilities from FA.05 and FA.11 meet; it names the
six owners the architecture separates **[CTO]**.

| Owner | Owns | Does not own |
|---|---|---|
| **LivaRava UI** | Shared presentation and interaction components, their tokens and styles | Routing, state, API, entity rules |
| **Product composition** | Pages, entity components, shell composition, product-specific content | Reimplementing a shared component |
| **Application state** | Redux modules, request lifecycle | Markup |
| **API integration** | The adapter, request builders, response parsing | Rendering, authorization |
| **Domain logic (frontend)** | View rules: validation messages, display grouping | Business rules owned by the Backend |
| **Backend** | Authorization, business rules, data, calculated values | Presentation |

## 12. Shared UI integration (FA.11)

Shared implementation lives in LivaRava UI. This canon governs the boundary
and the adoption, not the implementation.

1. **Candidate rule.** A UI pattern implemented in more than one frontend is a
   direct candidate for LivaRava UI **[CTO]**.
2. **No automatic components.** A candidate becomes a shared component only
   when the responsibility and the reuse justify it. A set of similar
   fragments may become one component, a composition of existing components,
   a style rule, or stay local with a recorded reason **[CTO]**.
3. **Presentation only.** LivaRava UI components take props and emit
   callbacks. They do not call the API, read the store, route, or decide
   permissions **[N]**.
4. **Adoption path.** Follow the lifecycle in [`style.md`](./style.md):
   discover, compare, select, consolidate, adopt, deprecate, maintain **[E]**.
   Adopt a shared component only from a published, recorded revision of
   LivaRava UI **[N]**. A verified canonical component has priority over an
   equivalent local implementation **[CTO]**.
5. **Before the shared component exists.** Put the canonical copy in
   `components/common/` and record it as a candidate, so adoption by other
   products can start from one copy rather than several **[N]**.
6. **Customization.** Product differences use props, composition or documented
   extension points. A product does not fork a shared component **[E]**.
7. **Removal.** After adoption, remove the local copy in the same change or by
   a recorded removal condition. A shared component and its local twin must
   not coexist indefinitely, and a local duplicate is not added where a
   suitable shared implementation exists **[CTO]**.
8. **Gaps are reported.** When LivaRava UI lacks something a product needs,
   the product records the gap for the UI owner and keeps a local, labeled
   implementation meanwhile. It does not edit the shared package from a
   product task **[N]**.

## 13. Styles and theming (FA.12)

Stylesheet ownership, Bootstrap first and the `styled-components` policy are
defined in [`style.md`](./style.md) **[E]**. This section adds the
architectural boundaries.

1. **Tokens are shared.** Colors, spacing, typography and breakpoints come from
   Bootstrap variables and LivaRava UI tokens. A product does not define
   independent values for them **[N]**.
2. **Layers.** Shared styles (UI package and common rules) are project-neutral.
   A product stylesheet holds only what is specific to that product
   **[E]**.
3. **Entity styles** live in the stylesheet that owns the component, not in a
   global file and not in another entity's file **[E]**.
4. **No theme forks.** There are no independent per-product themes. A product
   difference is a token override at one documented point **[N]**.
5. **Global rules** (selectors on tags, `.breadcrumb`, `.footer-*`, the body)
   change only under a task that names them (section 14) **[N]**.
6. **Shared page frames and helpers.** A rule used by several pages, such as a
   page frame or an actions row, is defined once in the shared layer. It is
   not copied into each product stylesheet **[N]**.
7. **Undefined classes** are removed or defined. A class name in markup with no
   rule behind it is a defect **[N]**.

## 14. Scope protection (FA.13)

A change to one resource or feature stays within that resource or feature
**[CTO]**.

1. **Protected set.** The shell (wrapper, header, footer, back-office layout,
   authentication wrapper), shared navigation and breadcrumb, global layouts,
   global styles and shared components are the protected set.
2. A task that does not name an item of the protected set does not edit it.
   If the task needs one, stop and widen the scope explicitly **[CTO]**.
3. **Widened scope** states what is touched, which products consume it, and
   the regression verification it needs (section 15) **[CTO]**.
4. **Cross-product changes**, such as changing a shared component or a global
   rule, need an explicit scope listing the affected products and a
   verification plan covering each **[CTO]**.
5. **No incidental cleanup.** Renames, formatting sweeps and style
   normalization are separate tasks unless the task is that cleanup **[N]**.
6. **Compatible removal.** Do not remove a global rule or shared class until a
   search shows no consumer uses it, and record the search **[N]**.
7. **Dependencies.** Package changes follow [`dependencies.md`](./dependencies.md)
   **[E]**, and are a separate task **[N]**.
8. **Reporting.** A change report lists protected-set files touched, or states
   that none were **[N]**.

## 15. Verification (FA.14)

Testing rules are owned by [`../tests.md`](../tests.md) (including the
verification terms: source, API contract, runtime, regression, visual) and
[`tests.md`](./tests.md). This canon does not restate them.

Architecture-specific rules:

1. Automated frontend tests do not create or modify real Backend resources;
   they use mocks or isolated test data, as [`tests.md`](./tests.md) requires
   **[CTO, E]**.
2. A report states the verification level actually reached. A source-level
   comparison, such as reading code or checking a class name, is not reported
   as runtime, integration or visual verification **[CTO, E]**.
3. Data preparation helpers (section 10) and state modules (section 8) are
   covered by suites without rendering, per [`tests.md`](./tests.md).
4. A change to a shared component, shell or global style is verified at
   regression and visual level, or the report states which level was not run
   and why **[CTO]**.

**Architecture compliance check** for review **[N]**:

- [ ] New entity components sit in a singular entity directory (section 3).
- [ ] No component serves a different entity from its directory.
- [ ] Files follow `<Entity><Role>` names (section 4).
- [ ] Pages compose; no entity markup or request body inline (sections 5, 7).
- [ ] HTTP goes through the adapter; no direct `fetch` in components (section 9).
- [ ] No duplicate of a common or shared component (section 12).
- [ ] No protected-set file changed without being named in the task (section 14).
- [ ] The report states the verification level reached.

## 16. Migration (FA.15)

The canon applies to new work from approval. Existing code moves
incrementally **[CTO]**.

1. **New code** follows the canon from the day it is activated (section 17).
2. **Touched code.** When a task changes a component, it follows the canon
   for what it touches, where that does not widen scope. It does not
   reorganize neighbouring files (section 14).
3. **Legacy forms.** Plural entity directories, initiative-named directories,
   direct `fetch` in components and retired compatibility layers are legacy.
   They stay until migrated and are not copied into new code **[N]**.
4. **Migration is its own task.** The canon is adopted incrementally through
   explicitly scoped tasks, and there is no mandatory mass migration **[CTO]**.
   A directory rename or consolidation is a task with a scope, a list of moved files and consumers, and regression
   verification. It is never a side effect of a feature **[N]**.
5. **Compatibility.** While two forms coexist, new code uses the canonical
   form, and an import path is changed only in the migrating task **[N]**.
6. **Consolidation.** Duplicates found in an audit follow the lifecycle in
   [`style.md`](./style.md), with a recorded removal condition **[E]**.
7. **Order.** Prefer migrations that remove duplication first, then those that
   rename or move **[N]**.
8. **Not mandatory everywhere at once.** A project that cannot adopt a rule
   yet records the deviation and its trigger for migration **[CTO]**.

## 17. Governance (FA.16)

1. **Ownership.** The CTO owns this canon and approves changes to it **[CTO]**.
2. **Approval.** A new rule becomes mandatory after CTO approval **[CTO]**.
   A rule proposed after this edition is marked **[N]** in its change and is
   guidance only until approved.
3. **Evidence.** A change proposes the rule, the evidence (a comparison, a
   defect or a measurement) and the migration it implies. The evidence is
   recorded in a report under `reports/`, per [`../reports.md`](../reports.md),
   and may name products; the canon does not.
4. **Single canon.** A rule is stated once. If another instruction already
   owns it, this canon links to it. Contradictions are resolved by amending
   one of the files in the same change, not by working around them.
5. **Deviation.** A project's deviation from a mandatory rule is recorded
   with a reason and a review trigger.
6. **Revision.** Review the canon when consolidation work, an audit or a
   platform change produces evidence that contradicts a rule. Releases follow
   [`../versioning.md`](../versioning.md).
7. **Open questions.** A question discovered later is reported to the CTO and
   recorded here until decided. A rule that depends on it is marked and not
   enforced. None is open in this edition.

### Activation

The canon takes effect only when all of these are done, in order **[CTO]**:

1. The CTO gives final acceptance.
2. Agent instruction loading is verified: each agent (Claude Code, Codex, GitHub
   Copilot) finds this file on demand for a relevant frontend task, and none
   loads it for an unrelated one.
3. `applyTo` is widened to the component, page, redux, `lib/` and style paths.
4. The canon is indexed in the agent entry points.

### Recorded follow-ups

| Follow-up | Reason |
|---|---|
| Review the other canonical instructions, including [`style.md`](./style.md), for product-specific references | Keep the whole instruction set product-independent. Separate task; this canon does not refactor other documents **[CTO]** |
| Register cross-product consolidation candidates for non-visual helpers | Section 10 rule 6; recorded in research reports |
