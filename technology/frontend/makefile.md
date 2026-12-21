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
