---
name: LivaRava Docker Rules
description: "Use for Dockerfiles, Compose, Makefiles, README deployment instructions, and frontend development deployment workflows in LivaRava projects."
applyTo: "**/Dockerfile, **/Dockerfile.*, **/docker-compose*.yml, **/compose*.yml, **/.dockerignore, **/Makefile, **/*.mk, **/README*, **/next.config.*"
---
# Docker Guidelines

- Keep the Node base image in sync with the `engines.node` field in `package.json`. When the project upgrades Node, update both together. If a newer supported Node release is safe for the project, prefer it.
- Use a slim image (for example `node:<major>-alpine`) and pin the major version explicitly, never `latest`.
- Do not reinstall what the base image already ships. `node:24-alpine` already contains yarn 1.22.22 at `/usr/local/bin/yarn`, so a line like `RUN apk add --no-cache yarn git` is a wasted layer; it is present in most LivaRava projects and should be removed. Install `git` only when the lockfile actually resolves a dependency from a git URL - grep the lockfile for `git+` before deciding.
- Copy `package.json` and the lockfile first, then install dependencies, then copy the rest of the source so dependency layers stay cached.
- Install with the lockfile enforced (for example `yarn install --frozen-lockfile --non-interactive`, `npm ci`, or `pnpm install --frozen-lockfile`), matching the project's package manager.
- Keep `.dockerignore` complete: exclude `node_modules`, `.next`, `.git`, and local environment files so they never enter the image.
- Do not bake secrets or credentials into images, Dockerfiles, or compose files. Pass them as environment variables or runtime secrets.
- In LivaRava projects the credentials live in `lib/Config.js`, which is selected by `make local` / `make master` from `lib/Config.local.js` / `lib/Config.master.js`. Those files are tracked by git and land in the image through `COPY . .`, and they carry values such as `SITE_API_KEY`, so an image built from a local checkout ships a live key. Treat that as the concrete thing this rule is about: move the keys to environment variables, or at minimum keep `lib/Config.*.js` out of the image and mount the config at runtime.
- Keep `EXPOSE`, the start command, and the compose port mapping consistent with the project's dev port as listed in the ports instructions (`ports.md`), which is the ports document for all LivaRava projects.
- After a dependency or Node version update, rebuild the image and verify the app starts and responds before finishing. Verify the version that is actually running, for example from the dev server banner, not just that the build succeeded.
- Beware the anonymous volume trap when verifying: `docker compose up --build` recreates the container but **reuses** the existing anonymous `node_modules` volume, so a rebuilt image can still run the previous dependency tree. After changing dependencies use `docker compose up --build --renew-anon-volumes`, or switch the service to a named volume so the reuse is explicit.
- The Docker environment is the reference runtime for installing, linting, testing, and building when Node is not available on the host.

## Frontend development deployment standard

This section is the single authoritative deployment standard for persistent
frontend development services. `technology/ports.md` remains the single source
for numeric port allocations and their evidence. Product repositories must
follow both documents; do not create a second port registry or a product-specific
deployment standard.

- Use the project's assigned host TCP port for the application port inside the
  container. Keep the port in the registry, Dockerfile `EXPOSE`, app start
  command, Compose publication, Makefile, and README aligned.
- Publish development ports on host loopback only:
  `127.0.0.1:<PORT>:<PORT>`. Bind the application process to `0.0.0.0` inside
  the container so Docker can reach it. A wildcard or other non-loopback host
  publication is an exception and requires explicit operator authorization
  and security review; an existing mapping is not authorization.
- Run persistent development services using `docker compose up` (attached) or
  `docker compose up -d`. Reserve `docker compose run --rm` for one-off tasks
  such as lint, tests, builds, dependency tools, or shells that should exit.
  Do not use `compose run` as the normal long-lived dev server.
- Give each application one stable Compose project identity and one primary
  application service with one persistent container by default. Set an
  explicit top-level Compose `name` or a stable `COMPOSE_PROJECT_NAME`; use a
  distinct identity for concurrently running worktrees. Do not scale the
  primary development service or use `compose run` to create a second server.
  Declared dependencies and other required services keep their own lifecycle.
- `docker compose up -d <service>` is the idempotent start/converge operation:
  with unchanged configuration and image it reuses the same container; it
  recreates the container when Compose detects a changed configuration or
  image. Keep image building explicit in `make build`; do not force recreation
  or renew volumes on every routine start. Use `--no-deps` only when required
  dependencies are already managed separately.
- Stop a service with `docker compose stop <service>` to retain its container
  and volumes. `docker compose restart <service>` restarts that existing
  container, but does not apply changed Compose configuration or image; use the
  start/converge operation to apply those changes. Never prune resources during
  routine start, stop, restart, or shell access.
- Mount source for hot reload and keep generated dependency/build directories
  in volumes. Prefer named volumes for stable persistent services. Preserve
  existing volume contents during routine lifecycle operations; do not use
  `down -v` as a normal stop command.
- Let Compose generate container names from a unique project name and service
  name. Avoid fixed `container_name` values that collide across projects or
  worktrees. Provide the lifecycle Makefile targets defined in
  `technology/makefile.md`; `run` manages the persistent service and one-off
  operations use separate targets.
- Document the local URL, any `basePath`, service lifecycle commands, and remote
  access method in the project README. Remote development access uses an SSH
  tunnel to the remote loopback-published port. Internal native Nginx routing
  is supported only after its route and upstream are confirmed; preserve HMR
  WebSocket forwarding. Coordinate SSH, Nginx and UFW changes centrally,
  preserve required Docker network communication, and do not expose
  development applications directly to the public internet without explicit
  authorization.
- No frontend project has permanent reference priority. Apply this standard to
  each project using its registered port, framework, and required dev behavior.

`livarava-accounts` SEC.5.3 is the initial lifecycle reference. Its handoff
reported a replacement container published on `127.0.0.1:3005` and its Compose
configuration uses `restart: unless-stopped`. The handoff marked HTTP and
authentication regression checks as pending; this is not evidence that those
checks later passed. Use `unless-stopped` where the project owner wants the
development container to return after daemon/host restart while respecting an
intentional manual stop. It does not replace explicit Compose lifecycle
commands.

### Canonical Next.js development example

Use the Node major and package manager required by the project. This example
uses the Sparks allocation only as a concrete illustration; other projects
must substitute their own registered service and port.

`Dockerfile`:

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile --non-interactive
COPY . .
EXPOSE 3013
CMD ["yarn", "dev", "--hostname", "0.0.0.0", "--port", "3013"]
```

`compose.yaml`:

```yaml
name: ${COMPOSE_PROJECT_NAME:-livarava-sparks-dev}

services:
  sparks:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "127.0.0.1:3013:3013"
    volumes:
      - .:/app
      - node_modules:/app/node_modules
      - next_cache:/app/.next

volumes:
  node_modules:
  next_cache:
```

The Dockerfile owns the app command and port; do not duplicate or override it
in Compose or the package script. If the framework requires a different
command syntax, preserve the same explicit bind address and registered port.

The seven required Makefile lifecycle targets and reusable recipes are defined
in `technology/makefile.md`; this Docker standard owns their container and
volume semantics. One-off commands use `docker compose run --rm` and must not
launch a duplicate persistent development server.

For remote development, a developer may forward the remote host's loopback
port to local loopback (replace the local port if it is already occupied):

```sh
ssh -N -L 127.0.0.1:3013:127.0.0.1:3013 livarava-develop
```

Then open `http://127.0.0.1:3013/sparks/`. Do not add this command to a shared
SSH configuration without coordinating the developer's local port and host
alias.

### Frontend compliance audit and migration matrix

This matrix records a static configuration review of available checkouts; it
does not assert that a container is currently running or reachable. Wildcard
means the Compose mapping omits a host IP. Confirm runtime state separately
with read-only `docker compose ps`, `docker ps`, and `ss` observations before
any migration. The authoritative numeric allocations and allocation evidence
are in `technology/ports.md`.

| Project | Configured port and publication | Current findings | Required migration action |
| --- | --- | --- | --- |
| `livarava-www` | 3000; wildcard | Dockerfile, Compose, package script, and README use 3000; port is repeated across Dockerfile/Compose/package command; fixed container name; `make up` persistent, `make run` uses one-off `compose run`; force recreate renews anonymous volumes. | Bind host to `127.0.0.1`; remove duplicate port overrides and fixed container name; use persistent `up` for dev; preserve volumes and document status/restart/tunnel commands. |
| `livarava-blog` | 3001; wildcard | Dockerfile command sets 3001; package dev script defaults to framework port; Compose relies on Dockerfile; fixed container name; README lacks dev port; `make build` starts the service. | Bind loopback; make one layer own explicit app port; remove fixed name; make build only build; document URL/lifecycle and standard Make targets. |
| `livarava-business` | Host 3002 → container 3002; wildcard | Persistent Compose path appears to run plain `next dev` (default 3000); Makefile one-off run overrides 3002, so paths differ; fixed container name. | Verify actual app listener, align persistent app command and mapping on registry port, bind loopback, remove fixed name and one-off server behavior; document URL and commands. |
| `livarava-community` | 3003; wildcard | Compose and Dockerfile command align; named `node_modules` and `.next` volumes; fixed container name; README lacks port/lifecycle details. | Bind loopback; remove fixed name; add standard README and lifecycle targets; preserve named volumes/hot reload. |
| `livarava-events` | 3004; wildcard | Compose and Dockerfile command align; fixed container name; README lacks dev port documentation. | Bind loopback; remove fixed name; add standard README lifecycle and remote access documentation. |
| `livarava-accounts` | 3005 → 3005; `127.0.0.1` | SEC.5.3 Compose binds loopback and uses `restart: unless-stopped`; Makefile has persistent run/up, stop, restart, bounded logs, shell, build and clean targets. It still has fixed `container_name`; shell has no stopped-service message; clean removes the container without an authorization guard. Handoff reported replacement started, with HTTP/auth checks pending. | Preserve loopback and restart policy; add stable project identity, remove fixed name, guard clean, improve shell failure guidance, verify dependency handling, and complete HTTP/auth checks before claiming acceptance. |
| `livarava-sites` | 3007; wildcard | Compose and Dockerfile command align; fixed container name; README lacks dev port documentation. | Bind loopback; remove fixed name; document URL, lifecycle, and SSH tunnel. |
| `livarava-finance` | Host 3009 → container 3009; wildcard | Persistent Compose path appears to use plain `next dev` (default 3000); Makefile one-off path overrides 3009; `up`/`build` use one-off `compose run`; fixed container name; Makefile uses `sudo docker-compose`. | Verify listener; align persistent port and command; migrate lifecycle to Compose `up`; make build build-only; remove fixed name and unnecessary sudo; bind loopback and document usage. |
| `livarava-mail` | 3011; wildcard | Dockerfile command explicitly binds `0.0.0.0:3011`; Compose aligns; fixed container name; README points to duplicate `PROJECT-PORTS.md`; anonymous generated volumes. | Bind host to loopback; remove fixed name; use named volumes if persistence is intended; replace duplicate registry reference with `technology/ports.md`; document lifecycle/tunnel. |
| `livarava-sparks` | 3013 → 3013; `127.0.0.1` | Current Compose, Dockerfile and README align; Dockerfile/Compose duplicate the port command; fixed name; Makefile `run` launches a one-off server with service ports; `up` force-recreates and renews anonymous volumes. Prior user snapshot showed legacy wildcard 3012 container; current runtime unverified. | Keep 3013 reservation; make app command own port and bind `0.0.0.0`; remove fixed name; make persistent `up` avoid automatic anonymous-volume renewal; do not launch a second server with `run`; verify/coordinate legacy 3012 retirement before releasing that port. |
| `livarava-framework` | 3200; wildcard | CRACO app/package and Dockerfile align; Compose mapping exists; Makefile `up` uses `sudo docker compose run --publish`, not persistent `up`; fixed container name; README vague. | Confirm registry ownership/collision with historical `framework-1`; use persistent `up`, loopback publication, no fixed name/sudo; document frontend lifecycle and port after owner confirms allocation. |
| `livarava-web` | Compose 4200, 7020, 7357; wildcard; Makefile one-off maps 4201 → 4201 | Ember frontend; Compose has no persistent `up` target; Makefile uses `sudo docker compose run --publish 4201:4201` although Compose declares 4200; auxiliary port purposes and listener targets are unclear. | Owner must identify each listener and required host/container mapping; reconcile 4200 vs 4201 and auxiliary ports in the registry; then use loopback publication and persistent Compose service. Keep uncertain auxiliary ports reserved until verified. |
| `livarava-mobile` | No Docker frontend config found | Expo/mobile project; outside persistent web frontend Docker standard. | No Docker migration. Document the project's supported mobile development flow and any required port separately after verification; do not infer a port. |
| Historical Quiz/Gift/Technology entries | 3006 / 3008 / 3010 | Registry reservations exist, but no matching current checkout/config was available in this audit. | Keep allocations; identify owner/config and audit when repositories become available. Do not reuse based on missing checkout alone. |
| Historical `livarava-framework-1` | 3200 | Historical registry entry; checkout/config unavailable. Potential collision with `livarava-framework` is unresolved. | Verify ownership and active deployment before changing/reusing either allocation. |

### Safe migration and verification procedure

1. Read the project's assigned port and evidence in `technology/ports.md`; inspect
   its Dockerfile, Compose, package scripts, Makefile, README, framework config,
   and any confirmed proxy/tunnel route. Record all listeners and mappings by
   host, protocol, bind address, and port.
2. Read current runtime state without changing it: `docker compose ps`,
   `docker ps --format 'table {{.Names}}\t{{.Ports}}'`, and
   `ss -ltnp`. Confirm which process owns each host port and whether old
   containers or wildcard publications remain. Treat access-denied or missing
   output as unverified, not as evidence of availability.
3. Coordinate a maintenance window with the project owner. Update the smallest
   coherent set of configuration/docs so app bind, container port, host port,
   README, Make targets and SSH/Nginx route agree. Preserve the registered
   allocation unless the registry owner approves a change.
4. Before startup, review the exact Compose configuration with
   `docker compose config` and confirm host publication is loopback-only and no
   conflicting listener exists. Preserve volumes and dev hot reload; never
   stop/recreate another project's service or change firewall rules as part of
   a project migration.
5. After owner-approved startup, verify `docker compose ps`, `docker ps`, and
   `ss`; confirm the container listens on `0.0.0.0:<PORT>` and host publication
   is only `127.0.0.1:<PORT>`. Check the local URL, HMR/WebSocket behavior, logs,
   and any documented SSH tunnel or confirmed internal Nginx route. Update the
   port registry with dated evidence and mark unverified observations clearly.

#### Legacy one-off container cutover

Do not treat an existing `docker compose run` container as disposable. Before
planning a cutover, inventory the old container ID, Compose project/service and
one-off labels, published ports and bind addresses, dependencies, networks,
mounts, and named/anonymous volumes. Read-only inspection can use
`docker compose ls`, `docker compose ps --all`, `docker ps -a`,
`docker inspect <container-id>`, and `docker volume inspect <volume>`; inspect
the Compose labels and port/mount details for the exact container. Review the
replacement with `docker compose config`, confirm its stable project identity,
service, registered port and volume mappings, and identify any port collision
before scheduling downtime.

The operator must authorize cutover separately. Preserve or back up required
data and record the old container ID before stopping it. Stop only that exact
old instance, start the persistent replacement with `make run`, then verify
the new container ID, loopback publication, registered port, logs, app
behavior, dependencies and volume contents. If verification fails, stop the
replacement and restart the recorded old container ID, then verify the
rollback. Remove the old container only in a separately authorized cleanup
step after successful acceptance; do not remove its volumes or shared
resources as part of cutover. Stop unused services only after their owner
confirms they are no longer needed. Inspect Compose orphans before proposing
cleanup; routine lifecycle targets never prune them. Image/build cache is
preserved by this procedure.

#### Lifecycle verification checklist

Capture `docker compose ps --all` and the primary container ID (`docker inspect`
or `docker compose ps -q <service>`) at each applicable checkpoint. For an
unchanged configuration and image, first and repeated `make run`, then
`make down` followed by `make run`, must retain the same container ID. `make
restart` must also retain it. A changed image/configuration may cause `make run`
to recreate the container; record and explain that ID change.

- First and repeated `make run`: service is running, dependencies are handled
  as documented, and the unchanged primary container ID is reused.
- First and repeated `make shell`: shell enters the running primary container
  without creating another one; record the ID. After `make down`, `make shell`
  fails clearly and leaves the stopped container unchanged.
- `make down`: only the primary application service stops; its container ID,
  named volumes, dependencies and build cache remain.
- `make run` after shutdown: the primary service returns using the same ID when
  configuration and image are unchanged.
- `make restart`: service restarts with the same ID; demonstrate `make run` is
  needed after a config/image change.
- `make build`: image builds with cache and no running service is stopped;
  verify the image ID and then run to apply an actually changed image.
- Volume persistence: verify mounts and a harmless test marker or existing
  non-sensitive dev artifact survives down/run; do not overwrite project data.
- Port/security: check `docker compose config`, runtime publication and the
  registered allocation in `technology/ports.md`; host bind is loopback unless
  an explicitly authorized exception is recorded.

Run this checklist when adopting the standard in a product repository. For
documentation-only changes, report the checks as not executed rather than
implying runtime verification.

No migration in this instruction update changes a product repository, service,
firewall, or live route. Internal Nginx remains planned unless its project
configuration and runtime are independently confirmed.

# Compose

- Mount the project, and keep the generated directories out of the host bind mount with their own volumes: `- /app/node_modules` and `- /app/.next`. Without the `.next` volume the dev server writes a root-owned `.next` into the checkout, which then blocks host tooling.
- Do not leave a dead top-level `volumes: node_modules:` declaration when the service uses an anonymous volume (`- /app/node_modules`). Either drop the declaration or reference it properly as `node_modules:/app/node_modules`. Most LivaRava projects currently carry the unused declaration.
- Do not add `CHOKIDAR_USEPOLLING`. It is a webpack-era setting that Turbopack does not read, so it only looks like file watching is configured. If hot reload is broken, the cause is almost always a missing `allowedDevOrigins` (see the Next.js instructions), not file watching.
- `:cached` on a bind mount is a macOS/osxfs option and a no-op on the Linux dev host. Harmless, but do not add it to anything new.

## Disk efficiency and build performance

### Image size optimization

- When a development image grows unexpectedly, inspect image layers first (`docker history`, `docker image inspect`) and remove the biggest avoidable layer inputs.
- Keep generated artifacts and local caches out of images via `.dockerignore` and Dockerfile copy scope; include only files needed for the dev runtime.
- Use multi-stage builds only when measurements show a real benefit for the target project (smaller image and/or faster rebuilds) without harming hot reload.
- Do not force production-only hardening patterns into development containers when they slow iterative workflows.

### Build cache management

- Order layers to maximize cache reuse: base tools -> dependency manifests/lockfiles -> dependency install -> app source.
- Avoid dependency reinstalls unless dependency manifests changed; source-only edits should reuse dependency layers.
- Distinguish storage classes during analysis: images, build cache, writable container layers, and volumes are tracked separately.
- Treat Docker storage totals carefully: shared layers can make per-object sizes appear additive even when bytes are reused.
- Keep the existing automated cache cleanup and disk monitoring flow intact; do not replace it with manual recurring cleanup steps.

### Volume management

- Prefer named volumes when data is expected to survive rebuild cycles and be managed explicitly (for example long-lived `node_modules`/build caches in stable local setups).
- Use anonymous volumes only for short-lived or intentionally disposable data.
- Before recommending any volume cleanup, inspect which containers reference each volume and identify likely stale entries.
- Never remove volumes automatically when they may contain valuable data.
- After dependency updates, ensure dependency volumes are refreshed (`--renew-anon-volumes` for anonymous volumes, or recreate the relevant named volume) so runtime dependencies match rebuilt images.

### Development server safety

- Never stop, restart, or remove active development containers without explicit approval.
- Never run destructive Docker cleanup commands automatically (`prune`, forced volume removal, image mass deletion).
- Inspect concrete targets (container/image/volume) before proposing deletion and describe expected impact.
- Keep Docker as the reference runtime; do not require direct host Node.js installation for standard dev/build/test workflows.

### Optimization workflow

When modifying a project Docker setup:

1. Inspect Dockerfile, compose files, `.dockerignore`, and package manifests.
2. Identify measurable inefficiencies (size, rebuild time, dependency reuse, startup cost).
3. Propose and apply the smallest safe change set.
4. Preserve project-specific behavior (ports, commands, mounts, hot reload flow).
5. Verify startup, dependency correctness, hot reload, and persistent data behavior.
6. Compare build time and disk consumption before and after.
