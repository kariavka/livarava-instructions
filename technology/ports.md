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
| `livarava-develop` | TCP | `127.0.0.1` | 3003 → 3003 | `livarava-community`, Next.js, `/community` | Current Compose/Makefile allocation; prior one-off wildcard publication was observed and then absent from later snapshots | Persistent `livarava-community-community-1` observed on loopback 2026-12-18; one Created one-off container remains without a published port |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3004 → 3004 | `livarava-events`, Next.js, `/events` | Reserved; Compose | Not verified |
| `livarava-develop` | TCP | `127.0.0.1` | 3005 → 3005 | `livarava-accounts`, Next.js, `basePath` none | Current Compose/Makefile allocation; SEC.5.3 handoff reported replacement started on loopback | Container `accounts` observed running on loopback 3005; it lacks the current Compose host-gateway mapping. HTTP/auth regression checks remain pending |
| `livarava-develop` | TCP | Unverified | 3006 → unknown | Quiz | Retained from the prior registry; no current project config/checkout found | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3007 → 3007 | `livarava-sites`, Next.js, `/sites` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Unverified | 3008 → unknown | Gift | Retained from the prior registry; no current project config/checkout found | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3009 → 3009 | `livarava-finance`, Next.js, `/finance` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Unverified | 3010 → unknown | Technology | Retained from the prior registry; no current project config/checkout found | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3011 → 3011 | `livarava-mail`, Next.js, `/mail` | Reserved; Compose and Makefile | Not verified |
| `livarava-develop` | TCP | Docker wildcard (host IP omitted) | 3012 → 3012 | Former `livarava-sparks` allocation | Prior user-provided `docker ps` snapshot showed wildcard publication; current Compose uses 3013 | No 3012 listener or container publication in the 2026-12-18 `ss`/`docker ps -a` snapshot. Historical use is confirmed; this point-in-time absence alone is not a general availability guarantee |
| `livarava-develop` | TCP | `127.0.0.1` | 3013 → 3013 | `livarava-sparks`, Next.js, `/sparks` | Current Compose, Dockerfile and README agree; current container uses project/container `livarava-sparks` and service `sparks` | Observed running 2026-12-18 as `livarava-sparks`; `docker inspect` confirms `127.0.0.1:3013→3013`. Container ID and API gateway test captured in SEC.5.E/F audit; recheck after network/firewall changes |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 3200 → 3200 | `livarava-framework` | Reserved; Compose. Historical inventory also listed `livarava-framework-1` on 3200, but that checkout was absent during this audit | Not verified; duplicate may still exist outside available workspace |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 4200 → 4200 | `livarava-web`, Ember dev server | Reserved; Compose | Not verified |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 7020 → 7020 | `livarava-web`, auxiliary configured port | Reserved; Compose | Not verified |
| `livarava-develop` (if deployed here) | TCP | Docker wildcard (host IP omitted) | 7357 → 7357 | `livarava-web`, auxiliary configured port | Reserved; Compose | Not verified |
| `livarava-develop` | TCP | `0.0.0.0` | 5001 → 5001 | Backend API host listener | Registry assignment and `run_api.py`; Nginx upstream uses `127.0.0.1:5001` | `ss -ltnp` observed a wildcard Python listener 2026-12-18; no API container appeared in the current `docker ps -a` snapshot. Sparks' Nginx-routed `/api/v2/` returned HTTP 200. Firewall/public reachability not verified |
| `livarava-develop` (if `livarava` Compose is deployed here) | TCP | Docker wildcard (host IP omitted) | 5002 → 5000 | `livarava` app container; app listener is port 5000 inside the container | Reserved; Compose maps host 5002 to container 5000; `run_app.py` listens on `0.0.0.0:5000` in its container | Not verified |

Expo in `livarava-mobile` has no explicit server port in its project config; its
CLI-selected port is not a reservation in this registry. Confirm its actual
listener before allocating a fixed host port.

The legacy 3006, 3008, and 3010 entries are preserved as **unverified
reservations**, not confirmed services. Verify ownership and configuration
before reusing them. Other project port inventories are point-in-time reports;
this file remains authoritative.

Sparks' earlier confirmed allocation was TCP 3012. The current Compose config
and running container use host/container TCP 3013 published on `127.0.0.1`;
`docker inspect` and `ss` confirmed that binding on 2026-12-18. An earlier
snapshot showed the former `sparks` container on wildcard 3012; the current
`docker ps -a` and `ss` snapshot showed no 3012 container publication or
listener. Treat 3012 as a former allocation with point-in-time absence, not as
a general availability guarantee or proof about firewall reachability.

In the current Sparks network, `docker inspect` reports network gateway
`172.18.0.1`, while the effective `local.livarava.com:host-gateway` entry inside
the container resolves to `172.17.0.1`. Host `ss` shows native Nginx listening
on `127.0.0.1:80` and `172.17.0.1:80`; a request from Sparks to
`http://local.livarava.com/api/v2/` returned HTTP 200. A previously supplied
snapshot reported Nginx 1.24.0 bound to `172.18.0.1`; current `nginx -v`
confirms version 1.24.0, while the newer listener is on `172.17.0.1`, matching
the effective host-gateway mapping. These gateway addresses are dynamic
runtime evidence; do not copy them into product configurations. The supplied
snapshot identified Backend 6.46.14; the current GET reconfirmed HTTP 200 but
did not recheck the Backend version.

## Backend routing and possible conflicts

- `run_api.py` listens on `0.0.0.0:5001`; the Nginx vhost uses the host-loopback
  upstream `127.0.0.1:5001`. Current `ss -ltnp` observed a wildcard Python
  listener and `docker ps -a` showed no API container in the inspected
  snapshot. Confirm the listener's service ownership and deployment mode before
  changing it; firewall/public reachability remains unverified.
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
| `livarava-develop` | TCP | `127.0.0.1` | 80 | Native Nginx local listener for `local.livarava.com` | `ss -ltnp` observed 2026-12-18; active vhost file and enabled symlink inspected; host-side GET returned 200 |
| `livarava-develop` | TCP | `172.17.0.1` (current Docker host-gateway mapping) | 80 | Native Nginx listener for container-to-host-gateway traffic | `ss` observed Nginx on this address; Sparks `/etc/hosts` resolves `local.livarava.com` to it and in-container GET `/api/v2/` returned HTTP 200 on 2026-12-18. Address is runtime evidence, not a value to hardcode in product Compose |
| `livarava-develop` | TCP | Public ingress address not observed | 443 | HTTP/TLS ingress | Present in checked-in Nginx site configs; listener/runtime not inspected |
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
  publication is the standard; several checked-in Compose mappings still omit
  a host bind address and therefore configure wildcard publication. Accounts,
  Community and Sparks are currently configured and observed loopback-only.
  Actual firewall reachability was not verified. Do not describe services as
  secured/internal solely from intent.
- Native Nginx is running with a `local.livarava.com` vhost bound to loopback
  and the currently verified host-gateway address; the in-container API GET
  succeeded. UFW status and behavior after firewall activation, host restart or
  Docker network recreation remain unverified. Keep wildcard app mappings and
  the Backend's `0.0.0.0:5001` listener under security review until host
  firewall reachability is checked.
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
  does not create an Nginx route. The current internal Nginx vhost routes
  `local.livarava.com` Backend API requests; it does not establish frontend app
  routes, which must be recorded and verified separately.
- Nginx upstream targets such as `127.0.0.1:3000` are destinations, not
  listeners or additional allocations. The checked-in `develop.conf` currently
  sends `/autocomplete` to port 3000 and uses Unix-socket uWSGI upstreams for
  API/app traffic; it does not prove that the other development apps are routed
  through Nginx.
