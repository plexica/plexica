[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/plexica/plexica)
[![CI](https://github.com/plexica/plexica/actions/workflows/ci.yml/badge.svg)](https://github.com/plexica/plexica/actions/workflows/ci.yml)

# Plexica v2

**A known structure for agent-built apps.**

Plexica is a multi-tenant SaaS platform with plugins, built so that the code an AI agent
writes can be checked. There is one way to do each thing: one data-fetching library, one
form library, one auth store, and no component file over 200 lines. Every feature has an
end-to-end test that runs through the browser, the API, the database, Keycloak and the event
bus, with no mocks of core services, and CI refuses the merge when one fails. An agent that
writes a plugin or a feature works inside these rules. The rules make its work checkable;
they do not make it correct.

Each tenant runs in an isolated PostgreSQL schema, authenticated via a dedicated Keycloak
realm, with plugin support through Module Federation.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) >= 24
- [Docker Compose](https://docs.docker.com/compose/) >= 2
- [Node.js](https://nodejs.org/) >= 24
- [pnpm](https://pnpm.io/) >= 8

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/plexica/plexica.git && cd plexica

# 2. Configure environment
cp .env.example .env

# 3. Start infrastructure services (PostgreSQL, Keycloak, Redis, object storage, Redpanda, Mailpit)
docker compose up -d

# 4. Install dependencies
pnpm install

# 5. Apply database migrations
pnpm --filter core-api db:migrate

# 6. Start the application (three separate terminals)

# Terminal A — Core API (http://localhost:3001)
pnpm --filter core-api dev

# Terminal B — Web UI / tenant frontend (http://localhost:3000?tenant=demo)
pnpm --filter web dev

# Terminal C — Admin UI (http://localhost:5174)  [not yet implemented — coming in Phase 2]
# pnpm --filter admin dev

# 7. Create a demo tenant (required before opening the web UI)
#    Provisions PostgreSQL schema + Keycloak realm + storage bucket.
#    --name and --admin-email are optional (default to slug and admin@<slug>.local)
pnpm --filter core-api tenant:create -- --slug demo --name "Demo" --admin-email admin@demo.local
```

## Stopping and Resetting

To stop all running containers without losing data:

```bash
docker compose down
```

To stop everything **and delete all Docker volumes** (PostgreSQL data, Keycloak configuration,
Redis cache, storage buckets, Redpanda topics):

```bash
docker compose down -v
```

> **Warning:** `docker compose down -v` is destructive and irreversible. All tenant schemas,
> Keycloak realms, uploaded files, and cached data will be permanently deleted. After running
> this command you will need to repeat steps 5–6 of the Quick Start (migrations and tenant
> creation) before the application can be used again.

## Design System — Storybook

The `@plexica/ui` package contains the shared component library and design tokens.
Launch Storybook to browse, test, and develop UI components in isolation:

```bash
pnpm --filter @plexica/ui storybook
```

Storybook opens at **http://localhost:6006**. It includes:

- All components from `packages/ui/src/` with interactive controls
- Design tokens (colours, spacing, typography)
- Dark/light theme switching via the toolbar (`@storybook/addon-themes`)
- Auto-generated docs for components tagged with `autodocs`

To build a static version of the Storybook (e.g. for CI artefacts or deployment):

```bash
pnpm --filter @plexica/ui build-storybook
```

> **Note:** Storybook is standalone — it does not require `docker compose` or the Core API to be running.

## Services

| Service      | Default Port | UI / Notes                         |
| ------------ | ------------ | ---------------------------------- |
| Core API     | 3001         | `http://localhost:3001`            |
| Web (tenant) | 3000         | `http://localhost:3000`            |
| Admin UI     | 5174         | `http://localhost:5174`            |
| Storybook    | 6006         | `http://localhost:6006`            |
| PostgreSQL   | 5432         | —                                  |
| Keycloak     | 8080         | `http://localhost:8080/admin`      |
| Redis        | 6379         | —                                  |
| Storage      | 9000 / 9001  | Console at `http://localhost:9001` |
| Redpanda     | 19092        | Kafka-compatible broker            |
| Mailpit      | 1025 / 8025  | SMTP UI at `http://localhost:8025` |

## Running Tests

The test suite mirrors CI exactly. The same `docker compose` stack, the same
commands, the same environment variables.

### Prerequisites

Infrastructure must be running before any test that touches the database,
Keycloak, Redis, object storage, or Redpanda. The root `.env` file (copied from
`.env.example` during Quick Start) provides the credentials.

### Unit and Integration Tests (Core API)

These tests run against real services — Keycloak, PostgreSQL, Redis, object
storage, and Redpanda. No mocks.

```bash
# 1. Start the full infrastructure stack (same as CI)
docker compose up -d --wait postgres keycloak redis storage redpanda mailpit

# 2. Apply migrations
pnpm --filter core-api db:migrate

# 3. Run unit + integration tests
pnpm --filter core-api test
```

### E2E Tests (Playwright — Chromium)

Playwright starts `core-api` and the Vite dev server automatically via
`webServer` in `playwright.config.ts`. You only need the infrastructure stack.
Browser authentication exercises the real Keycloak-hosted PKCE flow described
by ADR-023; Plexica does not collect credentials in an application form.

`global-setup.ts` runs before every test session and auto-provisions:

- Tenant fixtures, including an isolated tenant pair, via the `tenant:create` CLI
- Test users in each Keycloak realm
- The `plexica` login theme on both realms

The setup is **idempotent** — safe to re-run without wiping volumes.
Theme activation and its render probe are required. For local troubleshooting
only, `PLAYWRIGHT_ALLOW_KEYCLOAK_THEME_FALLBACK=true` permits the default
Keycloak theme and explicitly skips theme-specific assertions; CI rejects this
opt-in.

```bash
# 1. Start the full infrastructure stack
docker compose up -d --wait postgres keycloak redis storage redpanda mailpit

# 2. Apply migrations (required if running E2E without having run integration tests first)
pnpm --filter core-api db:migrate

# 3. Install Playwright browsers (only needed once, or after a Playwright version bump)
pnpm --filter web exec playwright install --with-deps chromium

# 4. Run the full E2E suite
pnpm --filter web test:e2e
```

To run a single spec or test by name:

```bash
pnpm --filter web exec playwright test logout
pnpm --filter web exec playwright test --grep "FCP"
```

To open the interactive Playwright UI:

```bash
pnpm --filter web exec playwright test --ui
```

### Full Reset (after `docker compose down -v`)

After wiping all volumes the provisioning state is gone. Run the full
sequence to restore a working test environment:

```bash
docker compose up -d --wait postgres keycloak redis storage redpanda mailpit
pnpm --filter core-api db:migrate
pnpm --filter web test:e2e   # global-setup re-provisions tenants and users
```

### Linting and Type Checking

```bash
# Type checking across all packages
pnpm typecheck

# Lint
pnpm lint
```

### Expected Results

| Suite                     | Command                       | Expected       |
| ------------------------- | ----------------------------- | -------------- |
| Unit + integration        | `pnpm --filter core-api test` | Successful run |
| E2E (Playwright Chromium) | `pnpm --filter web test:e2e`  | Successful run |

CI does not permit infrastructure or theme failures to become hidden skips.

## Changing Default Ports

Edit the relevant `*_PORT` variable in `.env` before running `docker compose up`.
For example, to run PostgreSQL on port 5433:

```bash
POSTGRES_PORT=5433
# Update DATABASE_URL to use port 5433 while retaining your existing credentials.
```

## Documentation

- [Specifications](docs/01-SPECIFICHE.md)
- [Architecture](docs/02-ARCHITETTURA.md)
- [Project Plan](docs/03-PROGETTO.md)
- [Plugin Development Guide](docs/04-SVILUPPO-PLUGIN.md)
