---
name: LivaRava Next.js Rules
description: "Use when creating or changing next.config.js, jsconfig.json, module path aliases, dev server flags, image domains, or when upgrading a LivaRava project to a new Next.js major version."
applyTo: "**/next.config.js, **/next.config.mjs, **/next.config.ts, **/jsconfig.json, **/tsconfig.json"
---
# Next.js Guidelines

- Target the Next version recorded in the frontend instructions baseline, and keep `eslint-config-next` on the same major.
- Read the Docker development deployment/connectivity standard and the port registry before touching a dev port, Backend origin or `basePath`. Container-side Backend calls use the shared `local.livarava.com` origin and preserve the API path; the `extra_hosts` mapping does not configure browser DNS. See `../docker.md` for the canonical route and browser/SSH access distinction. Do not assume a browser route exists unless it has been confirmed.

## Development origins and HMR

- Bind the Next.js process to `0.0.0.0` inside its container; publish the container port only on host loopback according to `../docker.md`. The browser may access the app directly at `127.0.0.1`, through an SSH tunnel, or through a configured internal Nginx route.
- Add `allowedDevOrigins` only for non-loopback development hostnames that the browser actually uses. Loopback origins such as `localhost` and `127.0.0.1` are allowed by default. If an internal Nginx route is used, configure the hostname that the browser sends and verify the forwarded `Host` header; do not list a production hostname.
- From Next 16 on, cross-origin dev resources are blocked by default. Hot reload may fail while pages still render:

```
⚠ Blocked cross-origin request to Next.js dev resource /_next/hmr from "local.livarava.com".
```

- When a configured development hostname is needed, the value must match the browser origin/host allowed by Next and the `Host` header forwarded by Nginx:

```js
allowedDevOrigins: ['local.livarava.com'],
```

- List only development hosts. `allowedDevOrigins` applies exclusively to `next dev` and guards dev-only resources such as `/_next/hmr`. Adding a production hostname like `www.livarava.com` is a dead entry.
- After adding it, restart the dev server and confirm the warning is gone from the container log. A `GET / 200` line is not proof: pages serve fine while HMR is broken.
- Treat a missing `allowedDevOrigins` as a bug in any project upgraded to Next 16, and check it as part of the upgrade rather than waiting for someone to notice that saving a file no longer refreshes the page.

## Production build

The mode table is in [`makefile.md`](./makefile.md#frontend-runtime--production-build-standard).

- `next build` (run in the container as `make build-app`) always uses the production API (`https://www.livarava.com/api/v2/`) and Accounts (`https://id.livarava.com`) addresses, also in a container started by `make dev`. Development addresses apply only when `NODE_ENV` is not `production`.
- The build validates the client configuration (including `NEXT_PUBLIC_*` values) and exits non-zero when the API or Accounts address is a development one, such as `local.livarava.com` or `local.id.livarava.com`.
- Vercel Build runs `next build` with production variables and needs no development value.

## Config options that changed

- `images.domains` is gone. Use `images.remotePatterns` with an explicit protocol and hostname per entry:

```js
images: {
  remotePatterns: [
    { protocol: 'https', hostname: 'store.livarava.com' }
  ]
}
```

- `--turbo` is a no-op from Next 16 on, because Turbopack is the default (the startup banner prints `(Turbopack)`). Harmless to keep for consistency with the other projects, but do not add it to anything new, and never treat it as the reason something works.
- Do not pass the dev port twice. Keep the port in the Docker `CMD`, the compose `command` and the `Makefile` target, and leave the `package.json` script as plain `next dev` - otherwise the log shows `next dev -p 3000 --turbo -p 3000`, which works only because the last flag wins.
- `i18n` in `next.config.js` still works for Pages Router projects and stays as is.

## Module path aliases (jsconfig.json)

- Aliases live in `jsconfig.json` `compilerOptions.paths`. Do **not** set `baseUrl`: TypeScript reports `Option 'baseUrl' is deprecated and will stop functioning in TypeScript 7.0` as an **error**, which is what makes the file show up red in the editor even while `next build` passes.
- Without `baseUrl`, every target must be relative or TypeScript reports `Non-relative paths are not allowed when 'baseUrl' is not set`. Next's own resolver is more permissive than the editor's, so the build can be green while the file is still red - fix both:

```json
{
    "compilerOptions": {
        "paths": {
            "@components/*": ["./components/*"],
            "@redux/*": ["./redux/*"],
            "@lib/*": ["./lib/*"]
        }
    },
    "include": ["**/*.js", "**/*.jsx"],
    "exclude": ["node_modules", ".next"]
}
```

- Keep `include` honest: list `**/*.ts` / `**/*.tsx` / `next-env.d.ts` only in projects that actually contain TypeScript. Drop alias entries whose target folder does not exist - `livarava-www` carried `@constants/*` pointing at a missing `constants/` folder with zero usages in the source.
- Verify an alias change with a production build, since every aliased import is resolved there (`livarava-www`: 221 alias imports across `@components`, `@lib`, `@redux`).
