---
name: LivaRava Frontend Docker Rules
description: "Use for the Next.js development container example, the frontend compliance matrix, the safe migration and verification procedure, Compose volume rules and Docker disk efficiency in LivaRava frontend projects. Continues ../docker.md."
applyTo: "**/Dockerfile, **/Dockerfile.*, **/docker-compose*.yml, **/compose*.yml, **/.dockerignore, **/Makefile, **/*.mk, **/README*, **/next.config.*"
---
# Frontend Docker Guidelines

This file continues [`../docker.md`](../docker.md), which keeps the shared Dockerfile rules, the deployment standard and the Frontend-to-Backend connectivity route. Port allocations remain in [`../ports.md`](../ports.md).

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
name: ${COMPOSE_PROJECT_NAME:-livarava-sparks}

services:
  sparks:
    container_name: livarava-sparks
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "127.0.0.1:3013:3013"
    extra_hosts:
      - 'local.livarava.com:host-gateway'
    volumes:
      - .:/app
      - node_modules:/app/node_modules
      - next_cache:/app/.next

volumes:
  node_modules:
  next_cache:
```

The fixed primary container name means this service cannot be scaled beyond
one replica. It must be unique on the Docker host; changing the Compose project
name alone does not change it. For another checkout, coordinate a stop or use a
distinct `container_name` as well as a distinct project name.

The Dockerfile owns the app command and port; do not duplicate or override it
in Compose or the package script. If the framework requires a different
command syntax, preserve the same explicit bind address and registered port.

The seven required Makefile lifecycle targets and reusable recipes are defined
in `technology/makefile.md`; this Docker standard owns their container and
volume semantics. One-off commands use `docker compose run --rm` and must not
launch a duplicate persistent development server.

For remote development, a developer may forward the remote host's loopback
Nginx and frontend ports to local loopback (replace occupied local ports):

```sh
ssh -N -L 127.0.0.1:8080:127.0.0.1:80 -L 127.0.0.1:3013:127.0.0.1:3013 livarava-develop
```

The developer workstation must separately resolve `local.livarava.com` to its
local loopback endpoint for browser-side API calls; when using the forwarded
8080 port, that browser-side API origin includes `:8080` and preserves the
client's API path. The container-side origin remains `http://local.livarava.com`
through `extra_hosts`. Open the frontend at `http://127.0.0.1:3013/sparks/`.
Do not add this command or a hostname override to shared SSH/host configuration
without coordination.

### Runtime mode configuration

The mode and its API and Accounts addresses reach the frontend as environment
variables set by the Makefile and passed through the existing Compose service
(`environment:` with production defaults, for example
`${LIVARAVA_ENV:-production}`). `make run` and `make dev` use the same service,
image and command; only the environment differs, so the container identity and
persistence rules below are unchanged. Compose never defaults to development
addresses. See the mode table in [`makefile.md`](./makefile.md#frontend-runtime--production-build-standard).

### Frontend compliance audit and migration matrix

The following matrix covers the nine requested frontend repositories. Compose
configuration was rendered read-only; runtime status is a dated snapshot and
can change independently. A wildcard publication means the host IP is omitted.
Container-side `host-gateway` is required when the application makes Backend
calls from inside the container; browser-side calls need the separate DNS/SSH
route described in `../docker.md`. Port allocations remain governed by `technology/ports.md`.

| Project | Compose config / port / identity | Runtime evidence (2026-12-18) | Backend gateway status | Gap and next migration action |
| --- | --- | --- | --- | --- |
| `livarava-www` | Project `livarava-www`; service `www`; configured container `www`; wildcard 3000→3000; anonymous generated dependency/cache volumes. | No container in the current `docker ps -a` snapshot. | No `extra_hosts`; whether Backend calls run in the container or browser was not established. | Bind loopback; primary container name `livarava-www`; trace call side, then add host-gateway for container-side calls; preserve volumes during lifecycle adoption. |
| `livarava-blog` | Project `livarava-blog`; service/container `blog`; wildcard 3001→3001; Dockerfile selects 3001 while package script uses framework default. | No container in the current snapshot. | No `extra_hosts`; container-side Backend use not confirmed. | Align one app-port source, bind loopback, primary container name `livarava-blog`, and trace API call side before adding host-gateway. |
| `livarava-events` | Project `livarava-events`; service/container `events`; wildcard 3004→3004. | No container in the current snapshot. | No `extra_hosts`; container-side Backend use not confirmed. | Bind loopback, primary container name `livarava-events`, adopt lifecycle; add host-gateway for container-side Backend calls. |
| `livarava-business` | Project `livarava-business`; service/container `business`; wildcard 3002→3002; persistent command appears to use Next's default 3000 while Makefile one-off path selects 3002. | No container in the current snapshot. | No `extra_hosts`; container-side Backend use not confirmed. | Resolve app listener mismatch, bind loopback, primary container name `livarava-business`, adopt lifecycle and trace API call side. |
| `livarava-community` | Project `livarava-community`; service `community`; generated container name; loopback 3003→3003; named volumes `livarava-community_node_modules` and `livarava-community_next_cache`. | `livarava-community-community-1` was running on `127.0.0.1:3003`; one `Created` one-off remains with no published port and two separately named anonymous volumes. An earlier wildcard one-off snapshot disappeared during this review; its removal timing/cause are unknown. | No `extra_hosts`; container-side Backend use not confirmed. | Set primary name `livarava-community`; inventory and preserve the one-off container's actual volume/network names before separately authorized cleanup; add gateway if server-side API calls are used. |
| `livarava-mail` | Project `livarava-mail`; service/container `mail`; wildcard 3011→3011; anonymous generated volumes. | No container in the current snapshot. | No `extra_hosts`; README documents browser-relative `/api/v2/bridge/mail`; server-side Backend calls not confirmed. | Bind loopback, primary name `livarava-mail`, migrate to persistent lifecycle; preserve the browser API path; add host-gateway only for container-side calls. |
| `livarava-sites` | Project `livarava-sites`; service/container `sites`; wildcard 3007→3007. | No container in the current snapshot. | No `extra_hosts`; container-side Backend use not confirmed. | Bind loopback, primary name `livarava-sites`, adopt lifecycle; trace SSR/client requests and add mapping when required. |
| `livarava-accounts` | Project `livarava-accounts`; service `accounts`; current Compose maps `local.livarava.com:host-gateway`, binds 3005→3005 to loopback, uses `unless-stopped` and named volumes; no explicit container name. | Container `accounts` runs on loopback 3005, but inspect shows `ExtraHosts=[]`; it predates the current Compose mapping. HTTP/auth regression remains pending per SEC.5.3. | Mapping is configured but not active in the current container. `NEXT_PUBLIC_BASE_URL` is `http://local.livarava.com`; preserve the client's API path. | After separately authorized convergence, verify effective mapping/API path; set primary name `livarava-accounts`; retain restart policy and complete HTTP/auth checks before acceptance. |
| `livarava-sparks` | Project/container `livarava-sparks`; service `sparks`; loopback 3013→3013; `unless-stopped`; `local.livarava.com:host-gateway`; anonymous generated dependency/cache volumes. | Running as `livarava-sparks`; inspect confirms `127.0.0.1:3013`, project/service labels and a persistent container. Handoff reports replacement of generated `livarava-sparks-sparks-1` with this name. | Container resolves the domain to `172.17.0.1`; host Nginx listens on `127.0.0.1:80` and `172.17.0.1:80`; in-container GET `http://local.livarava.com/api/v2/` returned 200. | Route is currently verified. Inventory/preserve its actual anonymous volumes and network before changing project/volume identity; recheck after UFW activation, host restart or network recreation. Browser DNS and SSH remain separate. |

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

#### Legacy one-off and generated-name container cutover

Do not treat an existing `docker compose run` or generated-name container as
disposable. Before planning a cutover, inventory the exact container ID and
name, Compose project/service and one-off labels, published ports and bind
addresses, dependencies, network names, mounts, and actual named/anonymous
volume names. Read-only inspection can use
`docker compose ls`, `docker compose ps --all`, `docker ps -a`,
`docker inspect <container-id>`, and `docker volume inspect <volume>`; inspect
the Compose labels and port/mount details for the exact container. Review the
replacement with `docker compose config`, confirm its stable project identity,
service, registered port and volume mappings, and identify any port/name
collision before scheduling downtime. Changing project identity can change
Compose-generated network and volume names; preserve and explicitly map the
existing resources or retain the old project identity during the cutover. Do
not assume similarly named resources contain the same data.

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

Capture both the primary container name and ID (`docker inspect` or
`docker compose ps -q <service>`) at each applicable checkpoint. For an
unchanged configuration and image, first and repeated `make run`, then
`make down` followed by `make run`, must retain the same container ID. `make
restart` must also retain it. A changed image/configuration may cause `make run`
to recreate the container; record and explain that ID change. Check names
separately: the repository-based fixed primary name must remain stable across
intentional recreation even though the container ID changes.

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
firewall, Docker daemon setting or Nginx route. The current native Nginx
Backend vhost and Sparks container path were confirmed read-only; UFW behavior
and persistence after host restart or network recreation remain unverified.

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
