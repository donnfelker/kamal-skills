# Kamal Skills Versions

Current versions of all skills. Agents can compare against local versions to check for updates.

| Skill | Version | Last Updated | Kamal Docs |
|-------|---------|--------------|------------|
| kamal | 1.0.0 | 2026-10-12 | 2.13.0 (`363484c`) |
| setup | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| config | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| deploy | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| build | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| rollback | 1.0.1 | 2026-12-19 | 2.13.0 (`363484c`) |
| servers | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| env | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| secrets | 1.0.1 | 2026-10-20 | 2.13.0 (`363484c`) |
| registry | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| proxy | 1.1.0 | 2026-12-19 | 2.13.0 (`363484c`) |
| accessories | 1.1.0 | 2026-12-19 | 2.13.0 (`363484c`) |
| ssh | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| cron | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| rollout | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| logging | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| app | 1.0.1 | 2026-12-19 | 2.13.0 (`363484c`) |
| hooks | 1.1.0 | 2026-12-19 | 2.13.0 (`363484c`) |
| prune | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| aliases | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| remove | 1.0.0 | 2026-06-30 | 2.13.0 (`363484c`) |
| upgrade | 1.0.1 | 2026-12-22 | 2.13.0 (`363484c`) |
| server-hardening | 1.0.0 | 2026-07-06 | 2.13.0 (`363484c`) |
| ci-deploy | 1.1.0 | 2026-10-20 | 2.13.0 (`363484c`) |
| local-ci-deploy | 1.0.0 | 2026-10-12 | 2.13.0 (`363484c`) |

## Recent Changes

### upgrade 1.0.1 (2026-12-22)

- `upgrade`: the Traefik accessory example binds `0.0.0.0:80:80` instead of a bare `80`, because accessory ports must include the bind address.

### hooks 1.1.0, accessories 1.1.0, proxy 1.1.0, app 1.0.1, rollback 1.0.1 (2026-12-19)

- `hooks`: documented the new `pre-app-remove` and `post-app-remove` hooks, which run around `kamal app remove` (and `kamal remove`).
- `accessories`: ports must include the bind address (`ip:host:container`); without one Docker binds all interfaces and the port is public. Added the `0.0.0.0` and IPv6 forms and noted that it also applies to `publish` in `options`.
- `proxy`: documented the `KAMAL_PROXY_READ_HEADER_TIMEOUT`, `KAMAL_PROXY_REQUEST_BODY_TIMEOUT` and `KAMAL_PROXY_IDLE_TIMEOUT` environment variables (set with `env` in `proxy/run/options`), and that `run.version` defaults to the minimum kamal-proxy version Kamal supports.
- `app`, `rollback`: `kamal version` example output updated to `2.13.0`.

### ci-deploy 1.1.0, secrets 1.0.1 (2026-10-20)

- `ci-deploy`: added `references/1password.md` for deploys whose secrets live in 1Password. `.kamal/secrets` keeps fetching with the `1password` adapter on the laptop and the runner; the runner installs the `op` CLI and authenticates with a read-only 1Password service account, so GitHub holds one token instead of a copy of each secret. The workflow template gains the optional install step and a deploy-step-only token. Service accounts and `1password/install-cli-action` are labeled 1Password conventions.
- `secrets`: fixed the service-account example, which dropped `--account`. The `1password` adapter refuses to fetch without it.

### kamal 1.0.0 (2026-10-12)

- Added the `kamal` entry-point skill. For broad or unclear Kamal requests, it reads the project's Kamal files, routes to the skill that covers the request, chains skills for multi-step jobs (first deploy, adding a database, a 1.x upgrade), and routes broad troubleshooting by where the failure shows up. It holds no commands or config keys of its own.

### local-ci-deploy 1.0.0, hooks 1.0.1, ci-deploy 1.0.1 (2026-10-12)

- Added the opt-in `local-ci-deploy` skill for teams that run tests locally and mark passing commits with [gh-signoff](https://github.com/basecamp/gh-signoff). A `pre-deploy` hook refuses to deploy a commit without a green signoff (fails closed, lets `kamal rollback` through, optional per-destination opt-out), and `references/deploy-on-signoff.md` has a GitHub Actions workflow that deploys when a signoff turns green on the tip of `main`. gh-signoff and GitHub statuses are labeled external conventions.
- `hooks` and `ci-deploy`: a related-skills pointer to `local-ci-deploy`. Their behavior is unchanged.

### ci-deploy 1.0.0 (2026-10-11)

- Added the `ci-deploy` skill — sets up `kamal deploy` from GitHub Actions after the tests pass on `main`, for any stack (Rails, Next.js, Phoenix, Rust, static sites): a dedicated deploy key with host-key checks, secrets in a GitHub environment, a workflow template, the GHA build cache, and verifying the first run.

### server-hardening 1.0.0 (2026-07-06)

- Added the `server-hardening` skill — inspects a Kamal server's exposure and guides the user through automated updates, firewall lockdown, and SSH hardening, with an explicit interview, a consent gate before any change, undo instructions, and read-only verification scripts.

### 1.0.0 (2026-06-30)

- Initial release of Kamal Skills — skills for deploying and operating applications with [Kamal](https://kamal-deploy.org), grounded in the official Kamal documentation.
