---
name: LivaRava Frontend Makefile Rules
description: "Use when writing the Docker lifecycle recipes of a LivaRava frontend Makefile: run, down, restart, logs, shell, build and clean recipes, service naming and the lifecycle checklist. Continues ../makefile.md."
applyTo: "**/Makefile, **/*.mk"
---
# Frontend Makefile Recipes

This file continues [`../makefile.md`](../makefile.md), which keeps the target list and the one-off project tools.

Use the registered service name and port from `../ports.md`. Set a stable,
repository-specific project identity in Compose as described in `../docker.md`.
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

## Frontend Runtime & Production Build Standard

Every LivaRava frontend runs and builds in one of the modes below. This section
owns the mode table and the rollout order; [`next.md`](./next.md) owns the
`next build` requirements, and [`docker.md`](./docker.md) owns how the settings
reach the container. The persistent Compose service keeps the semantics of the
seven lifecycle targets above.

| Command | Frontend | API | Accounts |
|---|---|---|---|
| `make run` | Local | Production | Production |
| `make dev` | Local | Development | Development |
| `next build` | Production build | Production | Production |
| `make build-app` | Production build | Production | Production |
| Vercel Build | Production build | Production | Production |

- **Production**: API `https://www.livarava.com/api/v2/`, Accounts `https://id.livarava.com`.
- **Development**: API `https://local.livarava.com/api/v2/`, Accounts `https://local.id.livarava.com`. The Accounts hostname is **pending verification**: the active Nginx configuration (`/etc/nginx/sites-enabled/local.livarava.com`, read 2026-12-21) defines only `server_name local.livarava.com`, so `local.id.livarava.com` is a candidate, not a confirmed route. Update this line once the hostname is confirmed or replaced.

`make build-app` runs the production build of the application in the
container. `make build` stays the image build of the service (see the lifecycle
above); it does not start a service and must not bake development addresses
into the image.

### Requirements

1. **Transport.** The mode and addresses travel as environment variables along
   Makefile → the existing Compose service → frontend runtime. `make run` and
   `make dev` use the same code and the same Compose service; switching modes
   re-applies the environment (`docker compose up -d`, which recreates the
   container only when its configuration changed) and never requires editing
   `Config` by hand. `make run` keeps its current behavior.
2. **Consistency.** Site ID is identical in both modes. The authentication
   callback and return URL match the selected environment. `make status` reports
   the mode of the running frontend and its actual API and Accounts addresses,
   read from the running container, not from the Makefile defaults.
3. **Explicit opt-in.** Development addresses activate only through
   `make dev`. `next build`, `make build-app` and Vercel Build always use the
   production addresses, including right after `make dev`: the frontend
   configuration honors the development mode only when `NODE_ENV` is not
   `production`.
4. **Build guard.** A production build validates the client configuration and
   fails when the API or Accounts address is a development one.

### Pilot: LivaRava Sparks

Acceptance criteria, each recorded with its result:

1. `make run` and `make dev` start the local frontend and switch the environment; `make status` confirms the actual addresses in each mode.
2. In both modes the API responds, sign-in and the callback return work, and Site ID is the same.
3. After `make dev`, a direct `next build` and `make build-app` use the production addresses in the built client configuration, and the build guard rejects development addresses.
   - Scenario: run `make dev`, then `make build-app`, and confirm that the client configuration of the build uses the production API and Accounts addresses. The same requirement holds for a direct `next build` and for Vercel Build.
4. For Vercel, the Build Command, environment variables and build result are verified. When the environment is unavailable, the result is **pending verification**.

### Rollout

After a successful pilot, bringing run and build into line with this standard is
the **first step of the next update of every LivaRava frontend project**,
before any other change in that update. Apply the standard, run the applicable
checks, and for a project that already conforms, confirm it with those checks.
Projects not otherwise being updated move at their next planned update.
