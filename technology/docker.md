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
- Give each single-instance development application one stable Compose project
  identity, one primary application service, and one persistent container. Use
  the repository name for the project and primary container, with a short
  functional service name. Name additional single-instance containers
  `<project>-<service>`. Declared dependencies and other required services keep
  their own lifecycle.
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
- Use `container_name` for the one primary container and additional
  single-instance containers so names follow the repository convention. A
  fixed name prevents scaling that service beyond one replica and must be
  unique on the Docker host. Changing only `COMPOSE_PROJECT_NAME` does not
  change an explicit `container_name`; before using another checkout, assign
  unique project and container names or coordinate stopping the existing
  instance. Provide the lifecycle Makefile targets defined in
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

## Frontend-to-Backend development connectivity

This section is the canonical container-side Backend access path. Frontend
Compose services that make Backend requests from server-side code use the
shared development origin and Docker's host-gateway mapping:

```yaml
services:
  <frontend-service>:
    extra_hosts:
      - 'local.livarava.com:host-gateway'
      - 'dev.livarava.com:host-gateway'
```

Apply both mappings to services that reach LivaRava through Nginx on the Docker
host during local development, and only to services that use these domains.
Native Nginx must listen on the Docker gateway address at the required port.
HTTPS clients inside the container must trust the TLS certificates of the
corresponding domains.

Use `http://local.livarava.com` as the development Backend origin for
container-side calls and preserve the API path expected by the client, such as
`/api/v2/`. Do not replace the origin with a per-host gateway IP or change the
client's expected path. `extra_hosts` affects name resolution only inside that
container; it does not configure the developer's host or browser.

The approved route is:

```text
Frontend container -> local.livarava.com -> Docker host-gateway ->
native internal Nginx -> Backend API
```

Discover the effective host-gateway centrally instead of copying an address
into product repositories. Inspect the running container's effective
`/etc/hosts` entry and `HostConfig.ExtraHosts`, compare it with the container
network gateway (`docker network inspect`), host interfaces (`ip -brief
address`), and Docker daemon host-gateway settings. Then confirm that native
Nginx listens on loopback and the verified host-gateway address. The Nginx
virtual host for `local.livarava.com` must proxy the expected API path to
`http://127.0.0.1:5001` on `livarava-develop`; do not expose the Backend port as
the frontend access route.

Start and verify the Backend API listener before testing the Nginx upstream;
start/reload native Nginx only through the centrally managed procedure. Keep
development HTTP on loopback/private Docker interfaces, preserve required
container-to-host and container-network traffic, and coordinate SSH, Nginx and
UFW policy centrally. Scope UFW to the intended loopback/Docker paths, not
public development HTTP. A firewall change must keep public SSH available and
must be tested against the actual Docker bridge paths before activation.

For a server-side gateway migration, the operator checklist is: record current
SSH access, UFW policy, Docker networks/bridges, host-gateway daemon setting,
Nginx listeners and Backend listener; determine the effective host-gateway
from a running container and compare it with host interface addresses; prepare
the Nginx vhost on `127.0.0.1` and that verified gateway with the upstream at
`127.0.0.1:5001`; validate Nginx configuration and the Backend API path; then
apply/reload Nginx and firewall changes only in an approved maintenance window.
Test API access from the host, a mapped frontend container and the browser as
separate clients. Confirm SSH remains available and container-to-host traffic
survives. Re-discover and retest after host restart, Docker daemon restart or
network recreation; roll back the centrally managed route/firewall change if
any check fails. Do not copy the observed server gateway address into product
Compose files.

Browser requests need a separate route: configure the browser machine's
approved DNS/hosts resolution and, for remote development, an SSH forward to
the loopback Nginx and frontend listeners. Preserve the `Host` header and API
path. For example, a developer may forward local port 8080 to remote Nginx
port 80 and the registered frontend port to its remote loopback publication;
the browser-side API origin must then include `:8080` if it uses that local
forward. Do not assume the container's `extra_hosts` entry affects browser
resolution, and do not publish development HTTP on a public interface to
avoid configuring SSH forwarding.

At this audit, `getent hosts local.livarava.com` returned no result on
`livarava-develop`; the developer workstation's DNS/hosts and SSH setup were
not inspected. Browser DNS and forwarded API access therefore remain a
separate adoption check even though the container-side Sparks route works.

Frontend-specific continuation (Next.js example, compliance matrix, migration procedure, Compose, disk efficiency): [`frontend/docker.md`](./frontend/docker.md).
