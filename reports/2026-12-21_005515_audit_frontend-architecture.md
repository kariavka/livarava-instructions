---
title: LivaRava Frontend Architecture Audit
date: 2026-12-21
created: 2026-12-21T00:55:15Z
updated: 2026-12-21T00:57:29Z
type: audit
scope: frontend-architecture
project: livarava-instructions
agent: Claude
status: complete-source-only
---

# LivaRava Frontend Architecture Audit (Task FA.1)

Read-only audit. Nothing was moved, renamed or modified; this report and `reports/README.md` (both new in this repository) are the only writes. Nothing here is an approved standard. Final decisions belong to the CTO. Evidence is source and git state as of 2026-12-21; no application was run.

## A. Executive summary

> **Revision (CTO guidance received after first draft):** `livarava-business` and `livarava-sites` are the primary architectural references; all other repositories are comparative. Findings below were re-weighted accordingly. The main change: entity-folder naming (FA-03) is **plural in both primary references**, which reverses the first draft's lean toward singular; it now goes to the CTO as an explicit decision, because the CTO's own examples (`components/post/`, `components/spark/`) are singular. A Business-vs-Sites comparison was added as section D2.

1. **The frontends already share one architecture.** Next.js Pages Router + React + Bootstrap 5.3 + Redux (thunk-style actions) + a per-repo `lib/Api.js` JSON:API adapter, with `components/`, `pages/`, `lib/`, `redux/`, `styles/`, `tests/`, `locales/`. Nine repositories follow it; they differ in maturity, not in shape.
2. **There is no written frontend architecture rule.** `technology/` has no document on directory layout, entity components or layout layering. The closest are `style.md` (reuse, "Best Implementation Wins", file ownership of SCSS) and `tests-frontend.md` (PascalCase file names). This is the gap `technology/frontend-architecture.md` would fill.
3. **Entity directories are the established unit of organization.** In both primary references the collection folder is **plural** (`livarava-sites`: `posts/ pages/ events/ leads/ projects/ users/ sites/`; `livarava-business`: `leads/ products/ projects/ users/ invoices/ documents/ properties/`), with files named `<Entity><Role>.js` (singular entity in the file name). The **singular** form (`post/`, `event/`, `spark/`) appears in `livarava-www`, `-events`, `-blog`, `-sparks` and Community's `post/`. Note the CTO example `livarava-sites/components/post/` **does not exist**; Sites has `components/posts/`. Redux uses both forms by design (`event.js` for one, `events.js` for the collection).
4. **`livarava-sites` already contains the better pattern than its own Events folder for resource management**: `components/common/Content{ActionMenu,VisibilityMenu,FilterPanel}.js` and `FeaturedToggle.js` are entity-neutral, prop-driven (they accept `editDisabled`, `deleteDisabled`, URLs) and are used by Pages and Posts. Events was not migrated and keeps near-copies (`EventActionMenu`, `EventVisibilityMenu`). The Community audit used Events as the reference; the best reference is the `Content*` set plus the `Page*` / `Post*` list items.
5. **Massive copy-paste across repos.** In 771 compared files under `components/` and `lib/`, `Header`, `Footer`, `FooterMenu`, `HeaderMainMenu/Search/UserMenu`, `Avatar`, `Workspace`, `Pagination`, `InputAutocomplete`, `Project*`, `Lead*`, `PostList*` exist in 5–8 repos each with divergent content; only `Model.js` (7 repos), `Storage.js`, `Navigation.js`, `Auth.js` and a few input components are byte-identical. These are the true shared-UI candidates.
6. **Community's `components/sparks/` is a product-initiative folder, not an entity folder.** Of 10 files, one is Spark-specific list/detail (`SparkViews`), one is a Spark data helper, and the rest are Back Office shell, access gate, Community, membership and Expert-search components. Used by `communities/`, `experts/`, `backoffice/` pages, none of which are about Sparks.
7. **Shared UI (`@livarava/ui`) is real but young:** consumed only by Community and Sparks (via vendored tarballs); its README still says 0.2.1 while `package.json` is 0.3.0; Icon is not verified.

## B. Repository inventory

| Repository | Purpose | Framework | Version(s) | Architecture | Revision / branch | Working tree |
|---|---|---|---|---|---|---|
| **livarava-sites** (primary) | Site/content management (Events, Pages, Posts, Leads…) | Next, Pages Router | next ^16.2.4, react ^19.1, bs ^5.3.8 | Entity dirs (plural), Redux, `@components` alias | d8f7b7e master | 1 modified |
| **livarava-business** (primary) | Business back office (leads, invoices, integrations) | Next | ^16.2.4, react ^18.2 | Entity dirs (plural), Redux, `lib/JsonApi.js` | 0ca6164 master | 1 |
| livarava-www | Public site, neurons, posts, consent | Next | ^16.4.6, react ^19.3.1 | Entity dirs (singular), Redux, `[[...path]]` catch-all | 8609f04 master | 1 |
| livarava-community | Community / Sparks back office | Next | ^16.5.3, react ^19.3.1, `@livarava/ui` 0.3.0 | Mixed; initiative folder `sparks/` | ece91b4 feature/sparks | 25 (in progress) |
| livarava-events | Events front office | Next | ^16.4.2, react ^19.3.1 | Entity dirs (singular), thin | 4ba8e5d master | 1 |
| livarava-accounts | SSO / sign-in | Next | 16.4.6 | Minimal components | c43e5ca feature/sparks | 19 (in progress) |
| livarava-sparks | Sparks front office | Next | ^16.4.2, `@livarava/ui` tarball | `spark/` singular, **no Redux**, `lib/*.mjs` helpers | 21e564e feature/sparks | 4 |
| livarava-mail | Mail client | Next | ^16.2.4, react ^19.1 | Own layout, Redux (reducers only), `JsonApi.js`, strongest tests | 02fdd25 hotfix/1.2.12 | 0 |
| livarava-blog | Blog | Next | ^16.2.6, react ^18.2 | Entity dirs (singular) | 6e4afb1 master | 0 |
| livarava-ui | Shared UI package + Playground | React lib | 0.3.0, react 18/19 | `src/components`, `controllers`, `icons`, `styles` | 3d4301c release/0.3.0 | 0 |
| livarava-finance | Finance | Next **14**, `app/` + `pages/` | ^14.1 | Outlier / legacy-looking | 2e2bdcf | 0 |
| livarava-web | Legacy Ember app | Ember, bs 4 | — | Legacy | 66c129b | 0 |
| livarava-framework, -mobile | CRA app; React Native 0.9-era | — | — | Out of scope (legacy) | — | — |
| livarava-cli, -cli-recent-tasks | Python tooling | — | — | Not a frontend | — | — |

Established production: sites, business, www, events, blog, mail. In-progress/experimental: community (feature/sparks), accounts, sparks, ui. Legacy/outlier: finance, web, framework, mobile.

## C. Existing architecture instructions

| Topic | Existing file | Coverage | Gap |
|---|---|---|---|
| Design system, reuse, "Best Implementation Wins", SCSS ownership | `technology/style.md` | Strong; defines lifecycle and audit matrix | Does not say where entity components live or how layouts layer |
| Packages, ESLint/TS pins, redux-bees replacement | `frontend.md` | Dependency-level only | No structure |
| API client | `api.md` | Client scope, paging contract | Does not cover Redux request lifecycle |
| Next config, aliases | `next.md` | Aliases | Does not cover routes |
| Header/Footer | `header.md`, `footer.md` | Shell parts | Not a shell/page/resource layering rule |
| Tests | `tests.md`, `tests-frontend.md` | PascalCase file names, test mapping | Mapping implies one folder per component group |
| Auth, i18n, privacy | `auth.md`, `i18n.md`, `privacy.md`, `consent.md`, `cookie.md` | Complete | — |
| Agent workflow | `agent-workflow.md` | Lifecycle | — |
| Data model naming | `conventions.md` | Backend | Reference only |

**Reference, do not duplicate:** `style.md` (Best Implementation Wins, lifecycle, deliverable matrix), `api.md`, `tests-frontend.md`, `header.md`/`footer.md`. **Contradiction/ambiguity found:** `style.md` names `livarava-www` and `-mail` as comparison candidates but says no permanent reference; `CLAUDE.md` calls `livarava-www` the "version reference" and `livarava-mail` the "dependency-footprint reference" — consistent (they are for versions, not architecture). **Missing:** entity directory naming, component responsibility split, shell/page/resource layering, Redux conventions, shared-UI adoption rules, global-style change rules.

## D. Comparative architecture matrix

| Aspect | sites | business | www | community | events | sparks | mail |
|---|---|---|---|---|---|---|---|
| Router | Pages | Pages | Pages | Pages | Pages | Pages | Pages |
| Entity dir naming | plural | plural | singular | mixed | singular | singular | by feature |
| Redux | yes (23 actions/24 reducers) | yes (23/24) | yes (27/28) | yes (16/17) | yes (10/11) | none | reducers only |
| API adapter | `Api.js` 306 l (redux-bees pattern removed) | 334 + `JsonApi.js` | 306 + `JsonApi.js` | 363 | 72 (still `redux-bees` dep) | 38 (`redux-bees` dep) | 301 + `JsonApi.js` |
| Aliases (`@components`) | yes (`jsconfig`) | no | yes | no (relative imports) | no | no | no |
| Styles | sites.scss | business, assistant | livarava, consent | community, livarava | per-entity scss | livarava | mail, assistant |
| Tests | 4 files | 7+ | 8+ | 8 | 1 | 2 | 8+ |
| Shared UI | no | no | no | `@livarava/ui` | no | `@livarava/ui` | no |

## D2. Business vs Sites: same functionality, different implementations

| Area | Sites | Business | Stronger approach (evidence) |
|---|---|---|---|
| Entity folder + file naming | plural folder, `<Entity><Role>` | identical | Equivalent (ESTABLISHED) |
| Shared resource controls | `common/Content{ActionMenu,VisibilityMenu,FilterPanel}`, `FeaturedToggle` used by Pages/Posts | only a `ContentFilterPanel` copy; Leads keep controls inline | **Sites** |
| List component size | `PageList` 64 l, `PostList` small; row/grid/placeholder split into files | `LeadList` 364 l, `LeadListItem` 303 l (vs 196 in Sites) — list embeds filtering, selection and rendering | **Sites** (smaller, role-separated) |
| List page | `pages/[sid]/pages/index.js` 384 l | `pages/leads/index.js` 587 l: fetch, filters, modal, pagination inline | **Sites**, though both heavy; neither extracts a page-level hook |
| Page frame | `.body` card, Breadcrumb, 2/10 toolbar | same | Equivalent |
| Sub-feature folders inside an entity | none | `leads/intelligence/`, `leads/tabs/` — domain-specific sub-features nested under the entity | **Business** (good model for Spark cycle/demand parts) |
| Pure domain helpers + tests | few | `leads/intelligence/scoring.js`, `lib/DateTime.js`, `Integrations.js`; 10 test files incl. `JsonApi.test.mjs` | **Business** |
| JSON:API helper | none (per-call parsing) | `lib/JsonApi.js` generic `getResources/getResource/flattenResource`, tested | **Business** (also copied in www, mail) |
| Path aliases | `@components`, `@lib` via `jsconfig.json` (`next.md`) | relative `../../` imports | **Sites** |
| Redux | 23 actions/24 reducers, `<entity>.js`/`<entities>.js`; filter-to-API mapping inside the thunk | same shape, 23/24; thunk contains `console.log('Fetch Leads...')` | Equivalent shape; Business thunk has debug logging debt |
| Forms/modals | `LeadFormModal` 183 l | **identical** (4 diff lines); `ProductFormModal` extra | Duplicate; neither is better — shared candidate |
| Item blocks | `ItemDataBlock`, `ItemImageBlock` | **identical** (0 and 6 diff lines) | Duplicate — shared candidate |
| Search/filter buttons | `buttons/SearchButton`, `FilterButton` used by Events page | same folder | Equivalent; shared candidate |
| Pagination | two divergent copies in one repo | one `common/pagination/` | **Business** (single copy); both to UI `Pagination` |

Implication for the standard: take structure, naming and the `Content*` controls from Sites; take `JsonApi.js`, pure-helper folders, sub-feature folders and test discipline from Business. Where both copy the same file (`LeadFormModal`, `Item*Block`, `Pagination`, `SearchButton`), that is the clearest shared-UI evidence in the primary references.

## E. Directory structure comparison

Common top level (all mature Next repos): `components/ pages/ lib/ redux/ styles/ public/ tests/ locales/ Dockerfile docker-compose.yml Makefile next.config.js eslint.config.mjs`. No `app/` (except finance), no `hooks/` anywhere. `lib/` files are PascalCase (`Api.js`, `Model.js`), consistent with `tests-frontend.md`. **Inconsistencies:** Sparks adds `.mjs` helpers in `lib/` (also Community `SparkQuery.mjs`) — acceptable for node-testable code, but not documented; Sites has two `Pagination.js` (`components/pagination/` and `components/common/pagination/`, different content); only Sites and www use `jsconfig` path aliases; `components/` top level mixes entity folders (`leads`), shared (`common`, `input`, `buttons`, `icons`, `images`), and cross-cutting (`consent`, `assistant`, `workspace`).

## F. Entity-oriented component patterns

| Entity | Repo : directory | Files |
|---|---|---|
| Post | sites `posts/` | `PostList`, `PostListItem`, `PostGridItem`, `PostListPlaceholder` |
| Post | www `post/` (33 files) | list + article + multi-step form (`PostForm*`, `PostFormStep*`, `PostFormPhase*`) |
| Post | events/blog `post/` | `PostList`, `PostListItem`, `PostArticle`, `PostSelect`, placeholders |
| Page | sites `pages/` | `Page`, `PageList`, `PageListItem`, `PageGrid`, `PageGridItem`, `PageListPlaceholder`, `PageImage`, `PageContentView`, language components |
| Event | sites `events/` | `EventList/ListItem/Grid/GridItem/ListPlaceholder/ActionMenu/VisibilityMenu`, ticket components |
| Lead | sites/business `leads/` | `LeadList`, `LeadListItem`, `LeadListPlaceholder`, `LeadItem`, `LeadItemPlaceholder`, `LeadStatus*`, `LeadFormModal`; business adds `intelligence/`, `tabs/` |
| Project | sites/business/www/events/blog | `ProjectList`, `ProjectListItem`, `ProjectListPlaceholder`, `ProjectSelect` (5 copies) |
| User | sites/business `users/`; www/events `user/` | `UserItem`, `UserSelect`, `UserAvatar` |
| Spark | sparks `spark/` | `SparkCard`, `SparkCatalog`, `SparkDetail`, `SparkProgress`, `SparkShare`, `ParticipationFlow`, `SubscriptionControl` |
| Spark | community `sparks/` | initiative folder (see P) |

**Established conventions (strong, 5+ repos):** file name = `<Entity><Role>.js` in PascalCase; list = `<Entity>List`, row = `<Entity>ListItem`, grid = `<Entity>Grid`/`GridItem`, loading = `<Entity>ListPlaceholder` / `<Entity>ItemPlaceholder`, single resource = `<Entity>Item`/`<Entity>Article`/`<Entity>`, picker = `<Entity>Select`, status = `<Entity>Status`. Actions: `<Entity>ActionMenu` (Events) or generic `Content*`. Filters: `Content FilterPanel` (Sites) and `FilterDateRange` (Business). Create/edit forms: modal (`LeadFormModal`, `ProductFormModal`) for small entities; routed pages/tabs for large ones (`pages/[sid]/pages/[pid]`, Events `[eid]`); multi-step form only in www `PostForm*`. **Singular vs plural: plural in both primary references; singular elsewhere — UNRESOLVED (CTO decision, FA-03).** **Evidence supporting the CTO requirement:** every mature repo, including both primary references, keeps entity components in an entity-named folder; no repo other than Community names a component folder after a product initiative. Business additionally nests domain sub-features under their entity (`leads/intelligence/`, `leads/tabs/`), a precedent for Spark sub-parts (cycle, demand) living under the Spark folder.

## G. Component responsibility patterns

| Responsibility | Most mature implementation | Notes |
|---|---|---|
| List / row | `sites/components/pages/PageList(Item)`, `posts/` | `Page*` uses generic Content* controls; Events duplicates |
| Grid / grid item | `sites/pages/PageGrid(Item)`, `events/EventGrid(Item)` | same data, `card h-100` |
| Placeholder | `<Entity>ListPlaceholder` with `placeholder-glow` | per entity; no shared skeleton |
| Image | `sites/components/pages/PageImage.js` (ratio, border, fallback) | lives in `pages/` but used by Events: **misplaced shared component** |
| Action menu | `sites/common/ContentActionMenu.js` (props-driven, disabled flags) | best; Events `EventActionMenu` is the duplicate |
| Visibility / featured | `ContentVisibilityMenu`, `FeaturedToggle`, `lib/Display.js` | data in `lib/Display.js` |
| Filters | `ContentFilterPanel` (fields config) | |
| Detail | www `neuron/`, sparks `SparkDetail`, sites `Page`/`PageContentView` | no common contract |
| Forms | www `PostForm*` (steps), business `*FormModal` | |
| Data prep | sparks `lib/SparkPresentation.mjs`, community `lib/SparkQuery.mjs`, `lib/Model.js` (shared) | helpers in `lib/` with `.mjs` and tests — the right place |
| Layout | `common/MainWrapper.js`, `AuthWrapper.js` | |

**Unnecessary combination:** Community `SparkViews.js` holds list view, row, grid item, placeholder, detail and filter form in one 259-line file (Sites splits per role). **Unnecessary fragmentation:** www `PostForm*` (33 files) is justified by steps but heavy; not a model for small entities.

## H. Application layout patterns

Every repo has `components/common/{MainWrapper,Header,Footer}`; pages wrap content in `MainWrapper`, which provides `bg-light`, `container-fluid`, `wrapper` offset. Entity pages then use a `.body` white card (Sites, Events, Business) and the common `Breadcrumb`. Layers: **shell** (MainWrapper, Header, Footer, AuthWrapper) → **page** (route file, breadcrumb, `.body`, toolbar) → **resource** (entity components). Community added a fourth, `BackOfficeLayout`, used by five route groups, and Sparks work modified it, the Breadcrumb and footer class — shell changes made from a resource task. Protective patterns found: header/footer have dedicated instruction files and `applyTo` globs; `style.md` file-ownership rule (rule goes in the owning file); no rule says a resource task must not edit shell. **PROPOSED:** shell files change only under their own task.

## I. Routing and state management patterns

**Routes:** Sites `pages/[sid]/<collection>/index.js` + `[id].js`, nested `[sid]/pages/[pid]/…`; Business `pages/<collection>/index.js` + `[xid].js` (dynamic param named per entity: `[lid]`, `[pid]`, `[iid]`); Community `pages/sparks/index.js`, `[id].js`, `communities/[id]/[[...section]].js`; www catch-all `[[...path]].js`; Events `[eid].js`. List state in URL query (`page`, filters) in Sites and Community; local `useState` for view mode (grid/list). `basePath` in Community (`/community`), documented in `ports.md`. **Parameter naming** (`[id]` vs `[lid]`) INCONSISTENT; entity-specific is the Business/Sites majority.

**State:** `redux/{actions,reducers,types.js,store.js}` in 7 repos; each entity has `<entity>.js` (single) and `<entities>.js` (collection) in both actions and reducers (Sites: `event.js`/`events.js`, `page.js`/`pages.js`, …) — ESTABLISHED. Community's new `sparks.js`/`spark.js` follows it, keyed by `queryKey` (stale-response protection) — PREFERRED addition worth carrying to Sites. Sparks front office uses no Redux (static catalog) — PROJECT-SPECIFIC. Mail has reducers without an actions folder (inline). Page-local fetching with `useEffect` + `Api` in older Community panels (`CommunityMembersPanel`, `ResourceSearch`) bypasses Redux — INCONSISTENT with the entity pattern.

## J. API integration patterns

`lib/Api.js` per repo (228–363 lines), all with `AbortController`/`signal` grep hits (6–13), JSON:API response parsing via `lib/JsonApi.js` in business/mail/www (122/95/150 lines, three different files), `lib/Model.js` identical in 7 repos. Events, Blog, Sparks (and finance) still list `redux-bees` in `package.json` although `frontend.md` retires it — LEGACY dependency drift. Paging follows `api.md`/`paging.md`. **Backend-authority check:** Sparks front office `lib/SparkPresentation.mjs` filters cards client-side (fixture-driven; acceptable for catalog data but must not become the production filter); Community `SparksAccess` is a presentation gate and documents that Backend decides; Community demand values are displayed, not calculated. No frontend duplication of authorization found beyond presentation gating.

## K. Shared UI candidates

| Pattern | Existing implementations | Best reference | Differences | Shared UI readiness | Recommendation |
|---|---|---|---|---|---|
| Resource list item + grid item | sites `Page*`, `Post*`, `Event*`; business `Lead*`, `Product*`; www/events/blog `Post*` | sites `PageListItem`/`PageGridItem` | field sets, actions | Not started (no catalog row) | Consolidate **after** Sites `Content*` adoption proves slots |
| Resource action menu | sites `ContentActionMenu` vs `EventActionMenu` | `ContentActionMenu` | Events adds tickets | Not in UI; Icon lacks eye/copy | Candidate; needs Icon additions |
| Visibility / featured controls | `ContentVisibilityMenu`, `FeaturedToggle`, `Display.js` | same | icon set | Icon gap (eye, star, lock, globe) | Candidate with Icon work |
| Image with ratio/fallback | `PageImage` (+ copies) | `PageImage` | misplaced in `pages/` | Missing | Strong candidate, small |
| List placeholder | 15+ `*ListPlaceholder` | any | per-entity markup | Missing | Candidate: skeleton row/card |
| Search / filter panel | `ContentFilterPanel`, `HeaderSearch`, Section toolbar | UI `Section` + `Search` | | Section 🟢, Search not verified | Adopt UI Section where used, keep FilterPanel as content |
| Grid/List switch | Sites events/pages pages; Community | Sites | inline per page | Missing | Candidate (tiny) |
| Pagination | 6 copies (two in Sites) | UI `Pagination` 🟢 | | Verified (revision unrecorded) | Consolidate into UI; delete copies |
| Breadcrumb | `common/breadcrumb` in 8 repos | UI `Breadcrumb` 🟢 | | Verified | Consolidate |
| Progress | Sparks `SparkProgress`, UI `Progress` | UI | | Verified | Done |
| Section (list shell) | UI only | UI | Not same as Sites `.body` layout | Verified 0.2.1 | Needs CTO decision: Section vs `.body` card |
| Header/Footer | 7 divergent copies | UI `header.jsx`/`footer.jsx` exist in src | | Unverified | Separate audit; not now |
| Dialogs / Forms / Icons | `*FormModal`, FontAwesome direct | — | | Icon 🟡 | Unresolved |

Boundary observed: UI = presentation/interaction; apps = routing, Redux, Api, composition, permissions; Backend = authority.

## L. Styles and theming findings

All Next repos use Bootstrap 5.3.x via `bootstrap/dist/css/bootstrap.css` plus `globals.scss`, `livarava.scss`, `header.scss`, `footer.scss` per `style.md`. Sites uniquely holds `sites.scss` with `.body`, `.content-list-actions`, `.event-dropdown-toggle::after`, container max-width overrides (720/920/1140) and BS4-style `.mr-1..5` helpers; Community copies `.body` and `.mr-*` only; Sites' `ml-*` classes are undefined everywhere. Entity-specific scss files exist in Events (`event.scss`, `post.scss`…). `@livarava/ui/styles.css` is global and unscoped (86 header/footer rules); imported after Bootstrap per UI README. Risks: global rule removal (Community `.breadcrumb`), class collisions (`.footer-menu`). Candidate for centralization: `.body`, `.content-list-actions`, dropdown-caret rule, spacing helpers. No independent product themes found or recommended.

## M. Cross-cutting conventions

Auth: `lib/Auth.js` + `localStorage.session` (`auth.md`), Auth.js identical in 4 repos. i18n: `locales/` + `i18n.md` modes. Errors/empty/loading: ad hoc per component; placeholders are the convention for loading. Accessibility: not systematically tested. Env/Docker/Make: per-repo, governed by `docker.md`, `makefile.md`, `ports.md`. Tests: `tests/*.test.mjs` native runner (`tests-frontend.md`); Sites has 4 test files for 2186 action lines; Mail is the strongest reference. Not expanded further.

## N. Architectural pattern catalog

| ID | Pattern | Area | Existing | Characteristics | Best reference | Class | Recommended convention | Exceptions | Confidence | CTO decision |
|---|---|---|---|---|---|---|---|---|---|---|
| FA-01 | Next Pages Router app skeleton | Structure | 9 repos | components/pages/lib/redux/styles/tests/locales | sites, community | ESTABLISHED | Keep | finance (`app/`), sparks (no redux) | High | — |
| FA-02 | Entity folder per resource | Components | all mature repos | `<Entity>*.js` | sites `pages/`, `leads/` | ESTABLISHED | Folder named for entity ownership | initiative folders (community `sparks/`) | High | — |
| FA-03 | Plural vs singular entity folder | Components | **plural in both primary refs** (sites, business); singular: www, events, blog, sparks, community `post/` | | primary refs (plural); CTO examples singular | UNRESOLVED (evidence: plural in primary refs; CTO examples singular) | Either keep plural for existing Sites/Business and use the CTO's singular for new entity folders, or rename; do not mix inside one repo | Migrating Sites/Business is large (13+ folders); Community already mixes | Medium | **Yes** |
| FA-04 | `<Entity><Role>` naming | Components | all | List/ListItem/Grid/GridItem/Placeholder/Select/Status | sites | ESTABLISHED | Keep | | High | — |
| FA-05 | Generic content controls | Components | sites `common/Content*`, `FeaturedToggle`; business holds only a copy of `ContentFilterPanel` | props-driven | `ContentActionMenu` | PREFERRED (Sites; Business lacks action/visibility equivalents) | Entity menus are thin wrappers or not needed | EventActionMenu tickets item | High | — |
| FA-06 | Duplicate entity menus | Components | sites events | near copies | — | LEGACY (evidence: Content* exists) | Migrate Events to Content* | | High | — |
| FA-07 | Shared image block | Components | `PageImage` in `pages/` | ratio, fallback | PageImage | SHARED UI CANDIDATE | Move to `common/` or UI | | High | Yes (target) |
| FA-08 | Shell/page/resource layering | Layout | all | MainWrapper → page → entity | sites events index | ESTABLISHED (unwritten) | Write rule: resource tasks do not edit shell | community BackOfficeLayout | High | Yes |
| FA-09 | `.body` page card | Layout/Style | sites, business, events, community | white bordered | sites.scss | ESTABLISHED | Centralize | | High | Yes (UI Section vs `.body`) |
| FA-10 | Redux single/collection pair | State | 7 repos | `<entity>.js`/`<entities>.js` | sites, community sparks | ESTABLISHED | Keep; add `queryKey` | | High | — |
| FA-11 | queryKey stale protection | State | community only | | community `redux/actions/sparks.js` | PREFERRED | Adopt in new collections | | Medium | — |
| FA-12 | Page-local fetch bypassing Redux | State | community panels | | — | INCONSISTENT | Decide: Redux for lists, local for pickers | pickers | Medium | Yes |
| FA-13 | `lib/Api.js` per repo + `JsonApi.js` | API | 9 | | www/mail | INCONSISTENT (3 JsonApi copies) | One shared JsonApi helper | | High | Yes |
| FA-14 | Retired `redux-bees` still declared | API | events, blog, sparks, finance | | `frontend.md` | LEGACY | Remove | | High | — |
| FA-15 | List state in URL query | Routing | sites, community | `page`, filters | community | ESTABLISHED | Keep | | Medium | — |
| FA-16 | Dynamic param naming | Routing | `[id]` vs `[lid]` | | business | INCONSISTENT | Entity-prefixed | | Medium | Yes |
| FA-17 | Path aliases | Config | sites, www | `@components` | `next.md` | INCONSISTENT | Adopt per `next.md` | | High | — |
| FA-18 | Shared UI package | UI | community, sparks | tarball install | `livarava-ui` | PREFERRED (in progress) | Adopt verified components only | tarball vendoring | Medium | Yes |
| FA-19 | Copy-pasted shell/inputs | UI | 5–8 repos | | — | SHARED UI CANDIDATE | consolidate via style.md lifecycle | | High | Yes (order) |
| FA-20 | Node-testable `.mjs` helpers | Tests/lib | community, sparks, mail | | mail | PREFERRED | Pure helpers in `lib/*.mjs`, test in `tests/` | | High | — |
| FA-21 | Entity-neutral CSS helpers | Style | sites.scss | | | SHARED UI CANDIDATE | Move to UI/globals | | Medium | — |
| FA-22 | Initiative-named component folder | Components | community `sparks/` | mixed responsibilities | — | INCONSISTENT | Split by entity | | High | Yes |

## O. Best reference implementations

Primary references are Sites and Business per CTO guidance; picks outside them are labelled.


List/row/grid: `livarava-sites/components/pages/` and `posts/`. Action/visibility/featured/filter: `livarava-sites/components/common/Content*.js`, `FeaturedToggle.js`. Page frame: `livarava-sites/pages/[sid]/events/index.js` (`.body`, 2/10 split). Redux collection with stale-response key: `livarava-community/redux/actions/sparks.js`. Node-testable helpers and tests: `livarava-mail/tests`, `livarava-sparks/lib/SparkPresentation.mjs`. Spark entity folder naming: `livarava-sparks/components/spark/` (non-primary; singular) vs Sites/Business plural convention. Generic JSON:API helper and tests: `livarava-business/lib/JsonApi.js`, `tests/`. Sub-feature folders: `livarava-business/components/leads/intelligence/`. Shared atoms: `livarava-ui` Section/Breadcrumb/Pagination/Progress.

## P. Community architecture case study

Context: `reports/2026-12-21_004043_audit_sparks-ui-root-cause.md` in `livarava-community`.

| Component | Actual responsibility | Current | Recommended location | Reference | Reason |
|---|---|---|---|---|---|
| SparkViews.js | Spark list, row, grid item, placeholder, filters, detail | `sparks/` | split into `components/spark/` : `SparkList`, `SparkListItem`, `SparkGridItem`, `SparkListPlaceholder`, `SparkDetail`, `SparkFilters` (or Content* panel) | sites `pages/`, sparks `spark/` | one role per file |
| SparkViewData.js | Spark cycle/label data prep | `sparks/` | `lib/SparkPresentation.mjs` (name used in livarava-sparks) | sparks/lib | helper, not component; tests already in `tests/` |
| BackOfficeLayout.js | Back Office nav shell for 5 route groups | `sparks/` | `components/common/backoffice/` (or `wrapper/`) | `common/wrapper/` | application-wide |
| BackOfficeAccess.js | Feature-flag/session gate | `sparks/` | `components/common/backoffice/` | `AuthWrapper` | application-wide gate, not Spark-specific |
| CommunityExpertsPanel.js | Experts of a Community | `sparks/` | `components/community/` | www/events entity dirs | Community entity |
| CommunityMembersPanel.js | Members of a Community | `sparks/` | `components/community/` | `common/member/` exists | Community/member entity |
| CommunitySiteRequest.js | Builds a Community site PATCH | `sparks/` | `components/community/` helper → `lib/` | | data prep misplaced |
| MembershipManager.js / MembershipManagerRequest.js | Membership management and request builder | `sparks/` | `components/member/` (+ request helper in `lib/`) | `common/member/` | Member entity |
| ResourceSearch.js | Generic autocomplete picker over Experts/Users | `sparks/` | `components/input/` (cf. `InputAutocomplete.js`) or `<Entity>Select` | `ExpertSelect`-style `UserSelect` | shared input |
| `lib/SparksAccess*.js`, `SparkQuery.mjs` | access policy, query building | `lib/` | stay (policy file name could drop plural) | | correct place |

Proposed structure (folder form follows decision S1; written singular per the CTO examples): `components/spark/`, `components/community/`, `components/member/` (merge with `common/member/` — CTO), `components/expert/`, `components/common/{backoffice,wrapper,breadcrumb,pagination}`, `components/input/`. Proposal only; nothing moved.

## Q. Proposed reference architecture (NOT approved)

- **Existing standard:** Pages Router skeleton (FA-01), `<Entity><Role>` names (FA-04), Redux pair (FA-10), PascalCase files, tests per `tests-frontend.md`.
- **Recommended consolidation:** Content* controls and `PageImage` to common/UI; one Pagination; one JsonApi helper; remove retired deps; `@components` aliases.
- **Proposed new rules:** (1) a component folder is named for the entity it presents (plural per Sites/Business, singular per CTO examples — decision S1); (2) shared presentation goes to `components/common/` first, UI package when reuse in 2+ apps is verified; (3) shell files (`MainWrapper`, `Header`, `Footer`, layouts, global SCSS, shared `Breadcrumb`) are edited only by a task that names them; (4) data preparation lives in `lib/*.mjs`, not in components; (5) collection Redux actions carry a `queryKey`.
- **Justified exceptions:** Sparks front office without Redux; www multi-step Post form; finance `app/` until retired.
- **Unresolved:** see S.

```
components/
  common/{wrapper,header,footer,breadcrumb,pagination,backoffice}/
  input/  consent/
  <entity>/   e.g. spark/ SparkList SparkListItem SparkGridItem SparkListPlaceholder SparkDetail SparkForm
lib/        Api.js Model.js JsonApi.js <Entity>Presentation.mjs
pages/<collection>/index.js  [id].js
redux/{actions,reducers}/<entity>.js <entities>.js
styles/  globals livarava header footer <product>.scss
```

## R. Inconsistencies and technical debt

Singular/plural folders; two Sites `Pagination`; Events duplicate menus; `PageImage` in `pages/`; three `JsonApi.js` copies; `redux-bees` residue in 4 repos; aliases in 2 of 9; Community initiative folder and shell edits; UI README at 0.2.1 vs package 0.3.0; Icon catalog unverified and lacking eye/star/lock/globe/copy; Sites' undefined `ml-*`/`min-width-0` classes; dead `InputDate` in www (noted in `frontend.md`); finance on Next 14.

## S. Required CTO decisions

1. Plural (Sites and Business, 13+ folders each) vs singular (CTO examples, www/events/blog/sparks) entity folder. Evidence favors plural for existing primary-reference code; singular for new folders is the CTO's stated example. No recommendation to mix within one repo.
2. Whether Sites `Content*` is the canonical resource-controls set and where it lives (common vs UI).
3. UI `Section` vs Sites `.body` card as the list-page frame.
4. Order of consolidation (Pagination/Breadcrumb first; Header/Footer separate audit).
5. Whether to merge `common/member/` with a `member/` entity folder in Community.
6. Redux required for collection lists or optional for pickers.
7. Rule text about shell edits.
8. Fate of finance, web, framework, mobile (out of scope here).

## T. Verification limitations

Source and git inspection only; no builds, tests, runtime or browser. Byte-identical comparison covered `components/` and `lib/` `.js/.mjs` files of nine repos (771 files), not `pages/`. Redux and API counts are file-level, not behavioral. Repos `livarava-finance`, `-web`, `-framework`, `-mobile` were inventoried, not studied. `livarava` backend and API docs were not re-read; Backend-authority conclusions rest on existing `api.md`/`conventions.md`. Community, Accounts and Sparks have uncommitted work; findings reflect that working tree. The CTO's example path `livarava-sites/components/post/` was not found; `posts/` was used.
