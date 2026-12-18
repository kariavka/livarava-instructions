---
name: LivaRava Development Port Registry
description: "Use when assigning, auditing, or changing a development host port, Docker port publication, container listener, infrastructure listener, local proxy route, or SSH forward in LivaRava projects."
applyTo: "**/Dockerfile, **/Dockerfile.*, **/docker-compose*.yml, **/compose*.yml, **/Makefile, **/next.config.js, **/next.config.mjs, **/next.config.ts"
---
# Development Port Registry

This file is the single authoritative registry for LivaRava development port
allocations, container mappings, and their evidence. The deployment and access
standard lives in `technology/docker.md`. A row marked **Reserved** records
configuration or an explicit reservation; it does not claim that a service is
running. A runtime listener is **Observed** only with a dated, read-only host
observation. Check conflicts by host, protocol, bind address, and host port; a
container port is a separate network namespace.

## Application and backend port allocations

Configuration and repository evidence below were inspected on 2026-12-18.
Unless stated otherwise, Docker Compose entries omit a host IP, so the declared
publication uses the Docker default wildcard bind; the actual IPv4/IPv6 socket
and firewall reachability were not observable in this audit. `host → target`
is `host port → container/listener port`.

| Host | Protocol | Bind address | Host → target | Project / purpose | Allocation state and evidence | Runtime listener |
|---|---|---|---:|---|---|---|
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3000 → 3000 | `livarava-www`, Next.js, `basePath` none | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3001 → 3001 | `livarava-blog`, Next.js, `/blog` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3002 → 3002 | `livarava-business`, Next.js, `/business` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3003 → 3003 | `livarava-community`, Next.js, `/community` | Allocation verified on `livarava-develop`, 2026-12-18; Compose and Makefile agree | Not verified in this audit |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3004 → 3004 | `livarava-events`, Next.js, `/events` | Reserved; Compose | Not verified |
| `livarava-develop` | TCP | `127.0.0.1` | 3005 → 3005 | `livarava-accounts`, Next.js, `basePath` none | SEC.5.3 Compose/Makefile allocation; handoff reported replacement started on loopback, 2026-12-18 | Current runtime not reverified; HTTP and authentication regression checks were pending in the handoff |
| `livarava-develop` | TCP | Unverified | 3006 → unknown | Quiz | Retained from the prior registry; no current project config/checkout found | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3007 → 3007 | `livarava-sites`, Next.js, `/sites` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Unverified | 3008 → unknown | Gift | Retained from the prior registry; no current project config/checkout found | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3009 → 3009 | `livarava-finance`, Next.js, `/finance` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Unverified | 3010 → unknown | Technology | Retained from the prior registry; no current project config/checkout found | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3011 → 3011 | `livarava-mail`, Next.js, `/mail` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3012 → 3012 | Legacy `livarava-sparks` container publication | Prior user-provided `docker ps` snapshot showed this mapping; current Compose config has moved to 3013 | May remain occupied/exposed until the old container is recreated; current runtime not verified |
| `livarava-develop` | TCP | `127.0.0.1` | 3013 → 3013 | `livarava-sparks`, Next.js, `/sparks` | Current Compose, Dockerfile, and README agree; registry allocation verified 2026-12-18 | Current runtime publication not verified; earlier free-port snapshot preceded this config change |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 3200 → 3200 | `livarava-framework` | Reserved; Compose. Historical inventory also listed `livarava-framework-1` on 3200, but that checkout was absent during this audit | Not verified; duplicate may still exist outside available workspace |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 4200 → 4200 | `livarava-web`, Ember dev server | Reserved; Compose | Not verified |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 7020 → 7020 | `livarava-web`, auxiliary configured port | Reserved; Compose | Not verified |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 7357 → 7357 | `livarava-web`, auxiliary configured port | Reserved; Compose | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 5001 → 5001 | `livarava` API container | Allocation verified on `livarava-develop`, 2026-12-18; Compose and `run_api.py` agree | Not verified in this audit |
| `livarava-develop` (if `livarava` Compose is deployed here) | TCP | Docker wildcard (host IP omitted) | 5002 → 5000 | `livarava` app container; app listener is port 5000 inside the container | Reserved; Compose maps host 5002 to container 5000; `run_app.py` listens on `0.0.0.0:5000` in its container | Not verified |

Expo in `livarava-mobile` has no explicit server port in its project config; its
CLI-selected port is not a reservation in this registry. Confirm its actual
listener before allocating a fixed host port.

The legacy 3006, 3008, and 3010 entries are preserved as **unverified
reservations**, not confirmed services. Verify ownership and configuration
before reusing them. Other project port inventories are point-in-time reports;
this file remains authoritative.

Sparks is now configured on host and container TCP 3013, with Docker publishing
only on `127.0.0.1`. The earlier `ss`/`docker ps` check found 3013 free before
this configuration was updated; it is not evidence that the new mapping is
currently running. The earlier user-provided `docker ps` output showed the old
`sparks` container published on wildcard TCP 3012. Confirm its current state
before considering 3012 available or assuming the loopback restriction is
active.

## Backend routing and possible conflicts

- `run_api.py` listens on `0.0.0.0:5001`; Compose publishes host 5001 to
  container 5001. This is the verified `livarava` allocation from
  2026-12-18, but no current listener was observed.
- `run_app.py` listens on container port 5000; Compose publishes host 5002 to
  that container port. The checked-in `www.conf` and `master.conf` route
  `/socket.io` to `127.0.0.1:5002`. A proxy target does not itself reserve or
  listen on that port. The older registry's statement that action routes
  directly use host port 5000 is not supported by the checked-in Nginx files;
  `develop.conf` routes app/API traffic through named Unix-socket uWSGI
  upstreams.
- `run_socketio.py` is an alternative startup script that selects port 5002.
  It is not the Compose `app` command. Running it as a host process while the
  Compose mapping `5002:5000` is active can conflict on host TCP 5002. Confirm
  which process owns `/socket.io` before changing either route or allocation.
- There is no Compose host publication for port 5000. It is the app container
  listener and must not be confused with host port 5002. A separately launched
  native app process on host port 5000 would be a different allocation and
  needs an explicit registry entry.
- Host TCP 6379 is published by the Redis Compose service. A pre-existing host
  Redis listener could prevent this wildcard publication or overlap with a
  native Redis service. An older `livarava-mail/PROJECT-PORTS.md` snapshot
  reported 6379 busy, but its live status is unknown. The monolith config also
  uses `localhost:6379`; whether each client runs on the host or in a container
  affects whether that address reaches host Redis or the client's own network
  namespace. Verify this before changing firewall or bind settings.
- Current checked-in Compose host ports are distinct across the available
  frontend configs. The historical 3200 overlap with `livarava-framework-1`
  remains open because that checkout/config could not be inspected.

## Infrastructure listeners and SSH forwards

These are infrastructure declarations, not application allocations. Their
configuration presence does not prove a running listener. Bind addresses are
shown as configured; unspecified `listen` addresses mean wildcard/default.

| Host | Protocol | Bind address | Port | Purpose | Evidence and state |
|---|---|---|---:|---|---|
| `livarava-develop` (if `livarava` Compose is deployed here) | TCP | Docker wildcard (host IP omitted) | 6379 → 6379 | Redis | Reserved by Compose; an older inventory snapshot reported a busy listener, current state unknown |
| `livarava-develop` (if `livarava` Compose is deployed here) | TCP | Docker wildcard (host IP omitted) | 7474 → 7474 | Neo4j HTTP | Reserved by Compose; runtime not verified |
| `livarava-develop` (if `livarava` Compose is deployed here) | TCP | Docker wildcard (host IP omitted) | 7686 → 7686 | Neo4j/Bolt mapping | Reserved by Compose; application config refers to 7687, so this needs reconciliation |
| `livarava-develop` | TCP | Public interface; address not inspected | 22 | SSH administration | Public SSH must remain available (task requirement); live socket/firewall not observed |
| Nginx target host, unverified | TCP | Wildcard/default | 80, 443 | HTTP/TLS ingress | Present in checked-in Nginx site configs; active host and listeners not verified. Native internal development Nginx is planned, not confirmed as deployed |
| Nginx target host, unverified | TCP | Wildcard/default (`listen 8080`) | 8080 | Nginx status endpoint | Present in `conf/nginx/conf.d/status.conf`; its loopback-only alternative is commented out; runtime and exposure are unverified |

No `LocalForward`, `RemoteForward`, or `DynamicForward` declarations were found
in the inspected project configs. User SSH configuration and active SSH
sessions were not inspected. A `LocalForward` binds on the SSH client's host;
a `RemoteForward` binds on the SSH server. Record each forward against the
host where its listening socket exists; do not treat an Nginx upstream or an
SSH forwarding destination as a port listener.

## Access and security status

- Public SSH access remains available and must not be blocked by port or
  firewall work.
- Application ports are intended for internal access. Loopback-only host
  publication is the standard; most current Compose mappings omit a host bind
  address and therefore configure wildcard publication. Accounts and Sparks
  are currently configured loopback-only. Actual reachability and firewall
  filtering were not verified. Do not describe services as secured/internal
  solely from intent.
- Native internal Nginx is planned. UFW configuration is in progress. Until
  both are verified, preserve the current required access paths and treat
  wildcard app publications as potentially externally reachable.
- Preserve required container-to-host connectivity when tightening UFW or
  changing bind addresses. Verify Docker bridge and host-gateway flows before
  applying any firewall policy; this registry update does not alter them.
- The source Nginx status config declares wildcard port 8080. Treat that as a
  security review item; do not expose it publicly without an explicit access
  policy.

Security status is separate from allocation status: a reserved port can be
unreachable, loopback-only, or publicly reachable depending on bind address,
Nginx, Docker, firewall, and host configuration.

## Registry update procedure

1. Inspect the current registry, all relevant project Compose/Docker/Makefile
   and app listener configs, Nginx routes, and host allocations before choosing
   a port. Preserve valid reservations; check collisions by host, protocol,
   bind address, and host port.
2. Record the container/listener port separately from the host-published port.
   A proxy upstream or `EXPOSE` declaration alone is not proof of a host
   listener. Do not confuse application, infrastructure, and SSH-forward
   ports.
3. Label each row as a configuration reservation, a server-verified
   allocation, or a dated observed running listener. Include the evidence date
   and source. Mark missing or blocked evidence as **Unverified**, never
   **Free**.
4. Prefer loopback host publication for internal applications where compatible
   with the planned proxy and required container-to-host connectivity. Keep
   public SSH reachable; coordinate any UFW or Nginx changes with the owner.
5. Update this registry as the single authoritative allocation record and add
   a concise entry under `Unreleased` in `CHANGELOG.md`. Do not change project
   configs, services, firewall rules, or infrastructure as part of a registry
   update unless explicitly authorized.
6. Verify read-only with host socket and Docker inspection where permitted,
   then run `git diff --check` and confirm only intended documentation files
   changed. Record blocked checks and remaining questions.

## Next.js local development

- Configure `allowedDevOrigins` for the actual browser origin and forwarded
  `Host` header. Include loopback origins only when direct local access is
  needed. Verify the current proxy headers instead of assuming a route exists.
- Keep each app's `basePath` aligned with its intended URL prefix. A basePath
  does not create an Nginx route; record/provision the route separately when
  the internal Nginx gateway is deployed.
- Nginx upstream targets such as `127.0.0.1:3000` are destinations, not
  listeners or additional allocations. The checked-in `develop.conf` currently
  sends `/autocomplete` to port 3000 and uses Unix-socket uWSGI upstreams for
  API/app traffic; it does not prove that the other development apps are routed
  through Nginx.
