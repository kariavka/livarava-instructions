---
name: LivaRava Makefile Rules
description: "Use when creating, editing, or updating a Makefile, make targets, or project task shortcuts for build, run, logs, release, and Docker workflows in LivaRava projects."
applyTo: "**/Makefile, **/*.mk"
---
# Makefile Guidelines

- For Docker-based repositories, implement the seven lifecycle targets below: `run`, `down`, `restart`, `logs`, `shell`, `build`, and `clean`. `shell` is mandatory when the project has a persistent Docker development service. `up` may remain as a compatibility alias for `run`; it must have identical semantics. Keep other project tasks such as `lint`, `test`, `build-app`, `update`, `release`, and `refresh` separate.
- Follow `docker.md` for the authoritative container lifecycle and security requirements, and `ports.md` for the project's allocation. A persistent development server uses Compose `up`; reserve `docker compose run --rm` for intentionally one-off commands.
- Use one stable Compose project identity and a repository-specific service variable. With unchanged configuration and image, repeated `make run` and stop/start must reuse the same primary container. Dependencies retain their separately declared lifecycle. Do not add `--no-deps` unless required dependencies are already managed separately.
- `make build` builds the service image with the normal build cache; it does not start or recreate a service. `make run` starts/converges it with `docker compose up -d` and does not implicitly build or force recreation. A changed image or Compose configuration may cause Compose to recreate the container.
- `make down` stops only the primary service using `docker compose stop`; it preserves the container, volumes, dependencies and build cache. `make restart` uses `docker compose restart` for the existing container; use `make run` to apply changed config/image. `make logs` follows the service with a bounded initial tail. `make shell` uses `docker compose exec` and must report how to start the service when it is stopped; it never creates a container.
- `make clean` is explicitly invoked, project-scoped container cleanup only. It must not remove named volumes, application data stored in volumes, images, build cache, dependencies, or shared Docker resources. Removing a container also deletes data in its writable layer; require separate operator authorization for that operation. Never use `docker compose down -v`, `docker system prune`, or volume/image pruning in routine lifecycle targets.
- The canonical Compose project identity is the repository name, set as a stable top-level `name` (or stable `COMPOSE_PROJECT_NAME`). For a single-instance project, the primary container name is also the repository name; additional single-instance containers use `<project>-<service>`. Such fixed names prevent scaling and must be unique on the Docker host. Changing only `COMPOSE_PROJECT_NAME` does not rename a fixed container. Check both names before running another checkout. See the lifecycle example below.
- When dependencies or the package manager change, update the Makefile commands so they use the same package manager as the lockfile (for example `yarn`, `npm`, or `pnpm`).
- Keep the run/dev target consistent with the project's dev port and the Docker compose service name.
- Every project must expose its tooling as targets, not as advice. Node is not installed on the dev host, so without these targets every session reinvents long `docker compose run` incantations - which is exactly what this rule exists to prevent. Required in addition to the targets above:
  - `lint` - run the project's linter inside the container.
  - `test` - run the project's test suite inside the container.
  - `build-app` - run the production build inside the container (distinct from `build`, which builds the image).
  - `update` - upgrade dependencies, then lint, test and build, inside the container.
## Docker lifecycle recipes

Use the registered service name and port from `ports.md`. Set a stable,
repository-specific project identity in Compose as described in `docker.md`.
`UP_FLAGS` should normally be empty; set it to `--no-deps` only when required
dependencies are managed separately. `clean` is deliberately guarded: the
operator must separately authorize removal of the primary container, and must
understand that its writable layer is discarded. Named volumes, image and
build cache are retained.

```makefile
.PHONY: run up down restart logs shell build clean

SERVICE ?= sparks
COMPOSE_PROJECT_NAME ?= livarava-sparks
UP_FLAGS ?=
CONFIRM_CLEAN ?=
export COMPOSE_PROJECT_NAME

run:
	docker compose up -d $(UP_FLAGS) "$(SERVICE)"

# Compatibility alias; keep the same persistent-service semantics as run.
up: run

down:
	docker compose stop "$(SERVICE)"

restart:
	docker compose restart "$(SERVICE)"

logs:
	docker compose logs --tail=100 -f "$(SERVICE)"

shell:
	@if ! docker compose ps --status running --services | grep -Fxq "$(SERVICE)"; then \
		echo "Service $(SERVICE) is stopped; start it with make run." >&2; \
		exit 1; \
	fi
	docker compose exec "$(SERVICE)" sh

build:
	docker compose build "$(SERVICE)"

clean:
	@test "$(CONFIRM_CLEAN)" = "$(SERVICE)" || { echo "Container removal requires separate operator approval; rerun with CONFIRM_CLEAN=$(SERVICE) after approval." >&2; exit 1; }
	docker compose rm --force --stop "$(SERVICE)"
```

The confirmation variable prevents accidental cleanup; setting it is not a
substitute for the required operator authorization. If a repository's
dependencies are already managed independently, `make run UP_FLAGS=--no-deps`
may be used; otherwise allow Compose to manage declared dependencies.

For `livarava-sparks`, the stable Compose project and primary container are both
`livarava-sparks`, while the service remains `sparks`. Its successful `make run`
handoff replaced the generated `livarava-sparks-sparks-1` name with
`livarava-sparks`; this confirms that naming transition, not container-ID reuse
across the lifecycle checklist below.

## One-off project tools

Lint, tests, production builds, dependency tools and short-lived task shells use
`docker compose run --rm --no-deps` only when dependencies are available
separately or the command does not need them. Do not use `compose run` to start
the persistent application, and do not use `--service-ports` to launch a
second copy of a running development server.

Canonical tooling form, with the service name taken from the ports registry:

```makefile
lint:
	docker compose run --rm --no-deps www yarn lint

test:
	docker compose run --rm --no-deps www yarn test

build-app:
	docker compose run --rm --no-deps www yarn build

update:
	docker compose run --rm --no-deps www sh -c 'yarn upgrade && yarn lint && yarn test && yarn build'
```
- Tests need no test dependency. Node 24's own runner plus a resolver hook is enough, and it is what `livarava-www` and `livarava-business` use since 2026-10-23, and `livarava-events` since 2026-11-19 (`livarava-mail` runs the same runner over `tests/*.test.mjs` without a hook): `"test": "node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --import ./tests/register.mjs --test tests/*.test.js"`. The hook (`tests/resolve.mjs`, registered from `tests/register.mjs`) adds what Next's bundler does and Node's ESM loader does not, so the tests load the application's own modules instead of a copy adapted to the runner: the `jsconfig.json` aliases (the hook reads the file only if it exists - `livarava-events` has none and needs no aliases), extensionless relative imports, directory imports resolved through the directory's `package.json` (`react-bootstrap/Modal`, whose `main` is preferred over `module` because the package's own ESM build assumes a bundler's CommonJS-default interop), and - in `livarava-www` since 2026-10-23 - JSX under `components/`, compiled with Next's own SWC binding (`next/dist/build/swc`, after `loadBindings()`). That last one is what lets a component be rendered with `react-dom/server` in a test without adding a transform or a testing-library dependency; server rendering runs no effects, so states that follow a settled request stay covered by the model's own suite. Without `--disable-warning` every file prints `MODULE_TYPELESS_PACKAGE_JSON`, because the projects are ESM source in a package without `"type": "module"`.
- Do not call `docker` through `sudo`. The developer account is in the `docker` group, so `sudo` is unnecessary, and it is what makes `node_modules` and `.next` root-owned inside the checkout, after which host tooling and the editor can no longer write there. Existing Makefiles still carry `sudo docker compose`; drop it when touching them.
- **`build-app` must force `NODE_ENV=production`.** The compose service sets `NODE_ENV=development` for the dev server, and `docker compose run` inherits it, so a plain `yarn build` runs `next build` with `NODE_ENV=development`. Next 16 then prerenders with dev-mode module instances and every page that calls `useRouter()` dies with `NextRouter was not mounted` - a context error that reads like an application bug and sends you hunting through `_app.js`, providers and `next.config.js` instead. `livarava-www` hides the trap by pinning it in the script (`"build": "NODE_ENV=production next build"`); do the same in every project, since that one place protects `make`, CI and a manual `docker compose run` alike. Cost of not knowing this, measured on `livarava-community`: about a dozen builds bisecting `_app.js`, the providers, `basePath`, `i18n` and `jsconfig.json`, all of them innocent.
- Mark non-file targets as `.PHONY` and use tabs for recipe indentation.
- Keep targets small and single-purpose. Do not embed secrets, tokens, or credentials in recipes.
- Do not reformat or change unrelated targets, and preserve edits the user already made to the Makefile.
- After changing a target, run it (or its safe equivalent) to confirm it works.
