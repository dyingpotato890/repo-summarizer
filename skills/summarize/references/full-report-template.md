---
tags:
  - architecture
  - documentation
  - type/project-report
project: "{{PROJECT_NAME}}"
date-documented: "{{DATE}}"
status: draft
---

# {{PROJECT_NAME}} — Architecture Document

#architecture #{{PROJECT_NAME_SLUG}}

<!-- FILL: Replace {{PROJECT_NAME}} with the actual project name throughout this document. Replace {{DATE}} with today's date (YYYY-MM-DD). Replace {{PROJECT_NAME_SLUG}} with a lowercase-hyphenated version of the project name for use as a tag. -->

---

## 1. Project Overview

<!-- FILL: Describe the main purpose of this project in 2-3 sentences. Include the problem it solves and who uses it. Example: "This is a REST API service that manages customer orders for an e-commerce platform. It is consumed by the web frontend, the mobile app, and third-party logistics partners." -->

**Purpose:**
_What problem does this project solve? Who are the end users or consumers?_

**Tech Stack Summary:**
<!-- FILL: List the primary languages, frameworks, and runtime environments. Keep it brief — a bullet per major technology. -->

- **Language:** _e.g. TypeScript 5.x / Python 3.12 / Go 1.22_
- **Runtime:** _e.g. Node.js 20 / JVM 21 / native_
- **Primary Framework:** _e.g. Next.js 14 / FastAPI / Gin_
- **UI Library (if applicable):** _e.g. React 18, Tailwind CSS_
- **Database:** _e.g. PostgreSQL 15, Redis 7_
- **Infrastructure:** _e.g. AWS ECS, Kubernetes, Vercel_

**Team / Ownership:**
<!-- FILL: If discoverable from package.json "author", pyproject.toml, CODEOWNERS, or README, record the owning team or individuals. Leave blank if not found. -->

| Role | Name / Handle |
|------|--------------|
| Owner | _e.g. @platform-team_ |
| Primary Contact | _e.g. @alice_ |
| On-Call / Escalation | _e.g. PagerDuty rotation_ |

---

## 2. High-Level Architecture

<!-- FILL: Draw the major system components (frontend, backend services, databases, queues, external APIs, CDN, etc.) and the relationships between them. Use the Mermaid diagram below as the skeleton — add, remove, or relabel nodes to match reality. Add a brief prose description after the diagram explaining what it shows. -->

```mermaid
graph TD
    Client["Client\n(Browser / Mobile)"]
    CDN["CDN\n(e.g. CloudFront)"]
    Gateway["API Gateway /\nLoad Balancer"]
    AppServer["App Server\n(Primary Service)"]
    Worker["Background Workers\n(Queue Consumers)"]
    Queue["Message Queue\n(e.g. SQS / BullMQ)"]
    DB["Primary Database\n(e.g. PostgreSQL)"]
    Cache["Cache\n(e.g. Redis)"]
    ExternalAPI["External APIs\n(third-party)"]
    Storage["Object Storage\n(e.g. S3)"]

    Client --> CDN
    CDN --> Gateway
    Gateway --> AppServer
    AppServer --> DB
    AppServer --> Cache
    AppServer --> Queue
    AppServer --> ExternalAPI
    Queue --> Worker
    Worker --> DB
    Worker --> Storage
```

> [!NOTE]
> <!-- FILL: Replace the diagram above with the actual system topology. Remove components that do not exist (e.g. if there is no CDN or queue, delete those nodes). Add components that are missing (e.g. separate auth service, analytics pipeline). -->

**Architecture Style:**
<!-- FILL: Describe the overall architectural style. Examples: "Monolithic Rails app deployed as a single process", "Microservices with 4 independent services behind a shared API gateway", "Serverless functions on Vercel + Supabase backend". -->

_e.g. Layered monolith / event-driven microservices / serverless_

---

## 3. Directory Structure

<!-- FILL: Run `tree -L 2 --dirsfirst` (or equivalent) at the project root and paste the annotated output below. Describe the purpose of each top-level directory and any non-obvious subdirectories. -->

```
{{PROJECT_ROOT}}/
├── src/                    # <!-- FILL: Main application source code -->
│   ├── api/                # <!-- FILL: Route handlers / controllers -->
│   ├── services/           # <!-- FILL: Business logic layer -->
│   ├── models/             # <!-- FILL: Data models / entities -->
│   ├── utils/              # <!-- FILL: Shared utility functions -->
│   └── config/             # <!-- FILL: App configuration loading -->
├── tests/                  # <!-- FILL: Automated tests (unit, integration, e2e) -->
├── migrations/             # <!-- FILL: Database migration files -->
├── scripts/                # <!-- FILL: Dev/ops helper scripts -->
├── docs/                   # <!-- FILL: Additional documentation -->
├── .github/                # <!-- FILL: GitHub Actions workflows and PR templates -->
├── docker-compose.yml      # <!-- FILL: Local development environment definition -->
├── Dockerfile              # <!-- FILL: Production container build instructions -->
└── README.md               # <!-- FILL: Project entry-point documentation -->
```

> [!TIP]
> <!-- FILL: Call out any directories that are generated (e.g. `dist/`, `.next/`, `__pycache__/`) and should not be edited manually. -->

---

## 4. Entry Points

<!-- FILL: Identify the files where execution begins — for a server, where does it bind to a port? For a CLI, where is `main`? For a frontend app, what is the root component and HTML entry? List all relevant entry points. -->

| Entry Point | File Path | Description |
|-------------|-----------|-------------|
| Server Start | `src/index.ts` | <!-- FILL: e.g. "Bootstraps Express, registers middleware, binds to PORT" --> |
| App Root Component | `src/App.tsx` | <!-- FILL: e.g. "Root React component, sets up router and providers" --> |
| CLI Main | `src/cli.ts` | <!-- FILL: e.g. "Parses argv and dispatches subcommands" --> |
| Worker Process | `src/worker.ts` | <!-- FILL: e.g. "Connects to queue and starts consuming jobs" --> |

> [!NOTE]
> <!-- FILL: If the project uses a framework that hides the entry point (e.g. Next.js `pages/_app.tsx`, Django `manage.py`, Rails `config/application.rb`), describe the framework's boot sequence briefly. -->

---

## 5. Core Modules & Responsibilities

<!-- FILL: List every significant module, service, or package in the project. For each entry, identify its file path relative to the project root, what it is responsible for, and what it exports (functions, classes, types) that other parts of the codebase depend on. -->

| Module | Path | Responsibility | Key Exports |
|--------|------|----------------|-------------|
| Auth | `src/services/auth.ts` | <!-- FILL: e.g. "JWT issuance, verification, session management" --> | <!-- FILL: e.g. `signToken`, `verifyToken`, `AuthMiddleware` --> |
| UserService | `src/services/user.ts` | <!-- FILL: --> | <!-- FILL: --> |
| OrderService | `src/services/order.ts` | <!-- FILL: --> | <!-- FILL: --> |
| Database Client | `src/db/client.ts` | <!-- FILL: e.g. "Initialises ORM connection, exports typed query client" --> | <!-- FILL: e.g. `db`, `transaction` --> |
| API Router | `src/api/router.ts` | <!-- FILL: e.g. "Registers all route handlers, applies middleware" --> | <!-- FILL: e.g. `router` --> |
| Config | `src/config/index.ts` | <!-- FILL: e.g. "Reads env vars, validates with Zod, exports typed config object" --> | <!-- FILL: e.g. `config` --> |

<!-- FILL: Add more rows as needed. Include at minimum: the data-access layer, the business logic layer, the API/routing layer, and any shared utility modules. -->

---

## 6. Data Flow

<!-- FILL: Trace the path of a typical important request or operation from the outside world into the system and back. Use the Mermaid flowchart below. Replace the example nodes with the real flow. Add a second diagram for a background/async flow if the project has one. -->

### Request / Response Flow (example: user places an order)

```mermaid
flowchart LR
    User -->|"HTTP POST /orders"| Router
    Router -->|"validates JWT"| AuthMiddleware
    AuthMiddleware -->|"passes req"| OrderController
    OrderController -->|"calls"| OrderService
    OrderService -->|"reads user"| UserRepository
    OrderService -->|"writes order"| OrderRepository
    OrderRepository -->|"SQL INSERT"| Database[(Database)]
    OrderService -->|"enqueues job"| Queue[(Queue)]
    Queue -->|"async"| EmailWorker
    EmailWorker -->|"sends"| EmailProvider["Email Provider\n(e.g. SendGrid)"]
    OrderController -->|"returns 201"| User
```

### Async / Background Flow

```mermaid
flowchart LR
    Queue[(Queue)] -->|"dequeues job"| Worker
    Worker -->|"processes"| BusinessLogic
    BusinessLogic -->|"updates"| Database[(Database)]
    BusinessLogic -->|"stores file"| Storage[(Object Storage)]
```

> [!NOTE]
> <!-- FILL: Replace the example flow with the actual critical path. If there is no queue/async processing, delete the second diagram. Add diagrams for other important flows (e.g. auth handshake, webhook ingestion, scheduled job). -->

---

## 7. State Management

<!-- FILL: Describe how application state is managed. Answer: What state solution is used (Redux, Zustand, React Context, Vuex, server-only state, etc.)? Where does state live (client, server session, database)? What patterns are used (flux, atoms, signals)? -->

**State Solution:**
_e.g. Zustand with slices / Redux Toolkit / React Query for server state + React Context for UI state / No client state — server-rendered only_

**Where State Lives:**

| State Type | Location | Technology |
|------------|----------|------------|
| Server / DB state | Database | <!-- FILL: e.g. PostgreSQL + Prisma --> |
| Session / Auth state | <!-- FILL: e.g. HTTP-only cookies / JWT in memory --> | <!-- FILL: e.g. express-session / jose --> |
| Client UI state | <!-- FILL: e.g. React component state / Zustand store --> | <!-- FILL: --> |
| Cache layer | <!-- FILL: e.g. Redis TTL cache --> | <!-- FILL: --> |
| Form state | <!-- FILL: e.g. React Hook Form --> | <!-- FILL: --> |

**Patterns Used:**
<!-- FILL: Note any specific patterns — optimistic updates, pessimistic locking, event sourcing, CQRS, etc. -->

> [!WARNING]
> <!-- FILL: Note any known state-related footguns — e.g. "The Redux store is reset on navigation. Always rehydrate from the API on mount." -->

---

## 8. Navigation & Routing

<!-- FILL: Describe how routing works. Is it file-based (Next.js App Router), config-based (React Router v6 routes array), convention-based (Rails routes.rb), or something else? List the top-level routes/views. -->

**Routing Strategy:**
_e.g. Next.js App Router (file-system based) / React Router v6 declarative routes / Express manual route registration_

**Top-Level Routes:**

| Route / Path | View / Handler | Auth Required | Description |
|--------------|---------------|---------------|-------------|
| `/` | <!-- FILL: e.g. `app/page.tsx` --> | No | <!-- FILL: e.g. Marketing landing page --> |
| `/dashboard` | <!-- FILL: --> | Yes | <!-- FILL: --> |
| `/api/v1/users` | <!-- FILL: e.g. `src/api/users.ts` --> | Yes (admin) | <!-- FILL: --> |
| `/api/v1/orders` | <!-- FILL: --> | Yes | <!-- FILL: --> |

<!-- FILL: Add all major routes. For REST APIs, list the resource groups rather than every endpoint (those belong in section 10). -->

**Route Guards / Middleware:**
<!-- FILL: Describe how protected routes are guarded. Example: "All `/api/*` routes pass through `AuthMiddleware` which validates the Bearer token. Unauthenticated requests receive 401. Admin routes additionally check the `role` claim." -->

---

## 9. API Layer

<!-- FILL: Document the API surface exposed by this project. If it is a pure frontend, document the APIs it consumes instead. -->

**API Style:** _e.g. REST JSON over HTTP / GraphQL / gRPC / tRPC_

**Base URL / Prefix:** _e.g. `/api/v1` in production at `https://api.example.com/v1`_

**Authentication:** _e.g. Bearer JWT in `Authorization` header / API key in `X-API-Key` header / Session cookie_

### Endpoint Groups

| Resource | Method | Path | Auth | Description |
|----------|--------|------|------|-------------|
| Users | GET | `/users` | Admin | <!-- FILL: List all users --> |
| Users | POST | `/users` | Public | <!-- FILL: Create user / register --> |
| Users | GET | `/users/:id` | Self or Admin | <!-- FILL: Get user by ID --> |
| Auth | POST | `/auth/login` | Public | <!-- FILL: Exchange credentials for JWT --> |
| Auth | POST | `/auth/refresh` | Refresh token | <!-- FILL: Rotate access token --> |

<!-- FILL: Add all endpoint groups. Do not list every variant exhaustively — group by resource and note the CRUD operations available. -->

**Error Format:**
<!-- FILL: Document the standard error response shape. Example:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "email is required",
    "details": [{ "field": "email", "message": "required" }]
  }
}
```
-->

**Rate Limiting / Throttling:**
<!-- FILL: e.g. "100 req/min per IP on public endpoints, 1000 req/min for authenticated users. Enforced via express-rate-limit." -->

> [!NOTE]
> <!-- FILL: If this project consumes external APIs rather than (or in addition to) exposing one, document those too — what third-party APIs does it call, how are credentials managed, and what happens on failure? -->

---

## 10. Database & Persistence

<!-- FILL: Document the data persistence layer. Cover schema overview, ORM / query builder used, and migration strategy. -->

**Database Technology:** _e.g. PostgreSQL 15 / MongoDB 7 / SQLite / DynamoDB_

**ORM / Query Layer:** _e.g. Prisma 5 / SQLAlchemy 2 / GORM / raw SQL via `pg`_

**Migration Strategy:** _e.g. Prisma Migrate (files in `prisma/migrations/`) / Alembic / Flyway / manual SQL scripts_

### Schema Overview

<!-- FILL: List the major tables/collections and their purpose. You do not need to list every column — just the entity name, its purpose, and the most important relationships. -->

| Table / Collection | Purpose | Key Relationships |
|-------------------|---------|------------------|
| `users` | <!-- FILL: Stores user accounts and profile data --> | <!-- FILL: has many `orders`, has one `profile` --> |
| `orders` | <!-- FILL: --> | <!-- FILL: belongs to `users`, has many `order_items` --> |
| `products` | <!-- FILL: --> | <!-- FILL: has many `order_items` --> |
| `sessions` | <!-- FILL: --> | <!-- FILL: belongs to `users` --> |

**Connection Pooling:**
<!-- FILL: e.g. "PgBouncer in transaction mode with pool size 20. Configured via DATABASE_POOL_SIZE env var." -->

> [!WARNING]
> <!-- FILL: Note any migration gotchas — e.g. "Never run migrations in a transaction for large tables (Postgres lock). Use `--disable-transactions` flag." or "Seed data is not idempotent — running seeds twice will duplicate records." -->

---

## 11. Packages & Dependencies

<!-- FILL: List the most important dependencies. Do not list every package — focus on the ones that shape the architecture or have non-obvious implications. Group by category. Check package.json / pyproject.toml / go.mod for versions. -->

| Package | Version | Purpose | Category |
|---------|---------|---------|----------|
| <!-- FILL: e.g. `express` --> | <!-- FILL: e.g. `^4.18` --> | <!-- FILL: HTTP server framework --> | Core |
| <!-- FILL: e.g. `prisma` --> | <!-- FILL: --> | <!-- FILL: ORM and query builder --> | Database |
| <!-- FILL: e.g. `zod` --> | <!-- FILL: --> | <!-- FILL: Runtime schema validation --> | Validation |
| <!-- FILL: e.g. `jose` --> | <!-- FILL: --> | <!-- FILL: JWT signing and verification --> | Auth |
| <!-- FILL: e.g. `bullmq` --> | <!-- FILL: --> | <!-- FILL: Redis-backed job queue --> | Async |
| <!-- FILL: e.g. `vitest` --> | <!-- FILL: --> | <!-- FILL: Unit and integration test runner --> | Testing |
| <!-- FILL: e.g. `@playwright/test` --> | <!-- FILL: --> | <!-- FILL: End-to-end browser testing --> | Testing |
| <!-- FILL: e.g. `eslint` --> | <!-- FILL: --> | <!-- FILL: Linting --> | Tooling |
| <!-- FILL: e.g. `prettier` --> | <!-- FILL: --> | <!-- FILL: Code formatting --> | Tooling |

> [!NOTE]
> <!-- FILL: Call out any packages with known version pinning constraints, security advisories, or unusual licensing requirements. -->

---

## 12. Configuration & Environment

<!-- FILL: Document every environment variable the application reads. Check `.env.example`, `config/`, `src/config/`, or any Zod/Joi schema that validates env. Also list configuration files and feature flags. -->

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `NODE_ENV` | Yes | `development` | <!-- FILL: e.g. Controls logging level, error verbosity, and optimisations --> |
| `PORT` | No | `3000` | <!-- FILL: HTTP server listen port --> |
| `DATABASE_URL` | Yes | — | <!-- FILL: PostgreSQL connection string --> |
| `REDIS_URL` | Yes | — | <!-- FILL: Redis connection string for cache and queue --> |
| `JWT_SECRET` | Yes | — | <!-- FILL: Secret used to sign access tokens — must be ≥32 chars --> |
| `JWT_EXPIRES_IN` | No | `15m` | <!-- FILL: Access token TTL --> |
| `SENTRY_DSN` | No | — | <!-- FILL: If set, enables Sentry error tracking --> |
| `FEATURE_NEW_CHECKOUT` | No | `false` | <!-- FILL: Feature flag for new checkout flow --> |

<!-- FILL: Add all env vars. Mark secrets explicitly as "Secret — never commit". -->

### Configuration Files

| File | Purpose |
|------|---------|
| `.env.example` | <!-- FILL: Template showing required env vars with dummy values --> |
| `src/config/index.ts` | <!-- FILL: Reads process.env, validates with Zod, exports typed `config` object --> |
| `tsconfig.json` | <!-- FILL: TypeScript compiler options --> |
| `eslint.config.js` | <!-- FILL: Linting rules --> |
| `docker-compose.yml` | <!-- FILL: Local dev dependencies (DB, Redis, etc.) --> |

**Feature Flags:**
<!-- FILL: Describe how feature flags are managed — env var booleans, LaunchDarkly, Unleash, a flags table in the DB, etc. List active flags if any. -->

> [!WARNING]
> <!-- FILL: Note any secrets that must be rotated periodically, or env vars that behave differently per environment (e.g. "STRIPE_KEY is live in production and test-mode in staging — verify before promoting"). -->

---

## 13. CI/CD & Automation Workflows

<!-- FILL: Document the automated pipelines. Check `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, `bitbucket-pipelines.yml`, etc. -->

**CI Platform:** _e.g. GitHub Actions / GitLab CI / CircleCI / Jenkins_

**Deployment Target:** _e.g. AWS ECS via ECR / Vercel / Heroku / self-hosted k8s_

### Pipeline Overview

```mermaid
flowchart LR
    PR["Pull Request\nOpened / Updated"]
    Lint["Lint & Type-check"]
    UnitTests["Unit Tests"]
    Build["Build / Compile"]
    IntegrationTests["Integration Tests"]
    Preview["Deploy Preview\nEnvironment"]
    Merge["Merge to main"]
    StagingDeploy["Deploy to Staging"]
    SmokeTests["Smoke Tests"]
    ProdDeploy["Deploy to Production"]

    PR --> Lint
    Lint --> UnitTests
    UnitTests --> Build
    Build --> IntegrationTests
    IntegrationTests --> Preview
    Merge --> StagingDeploy
    StagingDeploy --> SmokeTests
    SmokeTests --> ProdDeploy
```

> [!NOTE]
> <!-- FILL: Replace this diagram with the actual pipeline. If there is no staging environment, remove that step. If deployment is manual (e.g. "someone runs `./deploy.sh`"), note that instead. -->

### Workflow Files

| Workflow File | Trigger | What It Does |
|--------------|---------|--------------|
| `.github/workflows/ci.yml` | PR open / push | <!-- FILL: e.g. Runs lint, type-check, unit tests --> |
| `.github/workflows/deploy.yml` | Push to `main` | <!-- FILL: e.g. Builds Docker image, pushes to ECR, updates ECS service --> |
| `.github/workflows/release.yml` | Tag `v*` | <!-- FILL: e.g. Creates GitHub release, publishes npm package --> |

**Secrets in CI:**
<!-- FILL: List what secrets are stored in the CI platform's secret store (not their values). E.g. AWS_ACCESS_KEY_ID, DOCKER_HUB_TOKEN. -->

---

## 14. Testing Strategy

<!-- FILL: Document the testing approach. What is tested, at what level, with which tools, and where do tests live? -->

**Test Runners:**
_e.g. Vitest (unit + integration), Playwright (e2e), pytest (Python)_

**Coverage Tool:**
_e.g. Vitest built-in V8 coverage, reported to Codecov_

**Target Coverage:**
_e.g. 80% line coverage enforced in CI_

### Test Layers

| Layer | Tool | Location | What Is Tested |
|-------|------|----------|----------------|
| Unit | <!-- FILL: e.g. Vitest --> | `tests/unit/` | <!-- FILL: e.g. Pure functions, service logic in isolation with mocked dependencies --> |
| Integration | <!-- FILL: e.g. Vitest + Testcontainers --> | `tests/integration/` | <!-- FILL: e.g. API endpoints against a real test database spun up in Docker --> |
| E2E | <!-- FILL: e.g. Playwright --> | `tests/e2e/` | <!-- FILL: e.g. Critical user journeys in a real browser against the staging environment --> |
| Contract | <!-- FILL: e.g. Pact --> | `tests/contract/` | <!-- FILL: e.g. API consumer-driven contracts with partner services --> |

**Test Data Strategy:**
<!-- FILL: How is test data created? Factory functions? Fixtures? Seeded DB? Example: "Unit tests use in-line factory helpers in `tests/factories/`. Integration tests run against a seeded PostgreSQL container." -->

**Running Tests Locally:**
```bash
# Unit tests
# FILL: e.g. npm run test:unit

# Integration tests (requires Docker)
# FILL: e.g. npm run test:integration

# E2E tests
# FILL: e.g. npm run test:e2e

# All tests with coverage
# FILL: e.g. npm run test:coverage
```

> [!TIP]
> <!-- FILL: Note any test setup steps that are easy to miss — e.g. "Integration tests require the local Docker daemon to be running and will pull `postgres:15` on first run." -->

---

## 15. Development Setup

<!-- FILL: Write the step-by-step instructions to go from a fresh clone to a running local environment. Be explicit — do not assume the reader knows the project conventions. -->

### Prerequisites

<!-- FILL: List tools that must be installed before starting. -->

- Node.js <!-- FILL: version, e.g. 20.x LTS --> (use `nvm` or `fnm`)
- <!-- FILL: e.g. Docker Desktop 4.x -->
- <!-- FILL: e.g. pnpm 9.x (`npm i -g pnpm`) -->
- <!-- FILL: any other tools: Go, Python, Java, etc. -->

### Setup Steps

```bash
# 1. Clone the repository
git clone # FILL: repo URL
cd # FILL: repo directory

# 2. Install dependencies
# FILL: e.g. pnpm install

# 3. Copy environment variables
cp .env.example .env
# Edit .env and fill in the required values

# 4. Start local infrastructure (database, cache, etc.)
# FILL: e.g. docker compose up -d

# 5. Run database migrations
# FILL: e.g. pnpm prisma migrate dev

# 6. (Optional) Seed development data
# FILL: e.g. pnpm prisma db seed

# 7. Start the development server
# FILL: e.g. pnpm dev
```

### Key Scripts

| Script | Command | Description |
|--------|---------|-------------|
| Dev server | `<!-- FILL: e.g. pnpm dev -->` | <!-- FILL: Starts the app with hot reload --> |
| Build | `<!-- FILL: e.g. pnpm build -->` | <!-- FILL: Compiles to dist/ --> |
| Lint | `<!-- FILL: e.g. pnpm lint -->` | <!-- FILL: ESLint + type-check --> |
| Format | `<!-- FILL: e.g. pnpm format -->` | <!-- FILL: Prettier write --> |
| Test | `<!-- FILL: e.g. pnpm test -->` | <!-- FILL: All tests --> |
| DB migrate | `<!-- FILL: e.g. pnpm db:migrate -->` | <!-- FILL: Apply pending migrations --> |

> [!TIP]
> <!-- FILL: Add any non-obvious setup steps — e.g. "You must create an OAuth app on GitHub and set GITHUB_CLIENT_ID / GITHUB_CLIENT_SECRET before the auth flow will work locally." -->

---

## 16. Architecture Decisions & Patterns

<!-- FILL: Document the notable design patterns and architectural decisions made in this codebase, and — crucially — WHY they were made. This is the section that saves new developers from accidentally undoing deliberate choices. -->

### Design Patterns in Use

| Pattern | Where Used | Reason |
|---------|-----------|--------|
| Repository Pattern | `src/repositories/` | <!-- FILL: e.g. Decouples business logic from DB queries; makes unit testing easier by mocking the repository interface --> |
| CQRS | <!-- FILL: e.g. Order domain --> | <!-- FILL: e.g. Read models are optimized separately from write models for performance --> |
| Factory Functions | `tests/factories/` | <!-- FILL: e.g. Consistent test data creation without ORM coupling in tests --> |
| Dependency Injection | <!-- FILL: e.g. via InversifyJS or manual DI container --> | <!-- FILL: --> |

### Key Architecture Decisions

<!-- FILL: For each significant decision, briefly explain what was decided, what alternatives were considered, and why this choice was made. -->

#### Decision: <!-- FILL: e.g. Use Prisma over raw SQL -->
- **Chosen:** <!-- FILL: e.g. Prisma ORM -->
- **Alternatives considered:** <!-- FILL: e.g. Drizzle, Knex, raw pg -->
- **Rationale:** <!-- FILL: e.g. Type-safety at the query level reduces runtime errors; the team was already familiar with Prisma's migration model. -->

#### Decision: <!-- FILL: e.g. Monorepo vs. separate repos -->
- **Chosen:** <!-- FILL: -->
- **Alternatives considered:** <!-- FILL: -->
- **Rationale:** <!-- FILL: -->

<!-- FILL: Add one block per major architectural decision. -->

> [!NOTE]
> <!-- FILL: If there are Architecture Decision Records (ADRs) in the repo (often in docs/adr/ or .docs/decisions/), link to them here using [[wikilinks]] or relative markdown links. -->

---

## 17. Known Gotchas & Non-Obvious Behaviors

<!-- FILL: This is one of the highest-value sections. List the things that have bitten developers before — non-obvious behaviors, footguns, surprising conventions, "don't do X" patterns. Be specific. -->

> [!WARNING]
> <!-- FILL: e.g. "The `config` object is evaluated at import time. If you import a module that imports `config` in a test without setting the required env vars first, the process will throw and exit. Always set env vars before importing app modules in test setup." -->

> [!WARNING]
> <!-- FILL: e.g. "The `order.cancel()` method does NOT emit a domain event — you must call `eventBus.emit('order.cancelled', order)` manually after calling it. This is a known inconsistency tracked in issue #123." -->

> [!WARNING]
> <!-- FILL: e.g. "Running `pnpm prisma migrate dev` in a Docker container will fail because the migration runner cannot reach the host's file system for shadow database creation. Always run migrations from the host machine." -->

<!-- FILL: Add as many warnings as needed. Each one should save a future developer at least 30 minutes of debugging. -->

**Other Non-Obvious Behaviors:**

- <!-- FILL: e.g. "Pagination is 0-indexed in the API but 1-indexed in the UI components. The adapter in `src/utils/pagination.ts` handles the conversion." -->
- <!-- FILL: e.g. "The `createdAt` field is set by the database trigger, not the application. Do not attempt to set it programmatically." -->
- <!-- FILL: e.g. "Feature flag checks are cached for 60 seconds. Changes to flags in the admin panel are not reflected immediately." -->

---

## 18. Glossary

<!-- FILL: Define project-specific or domain-specific terms that would be unfamiliar to a new developer. Include abbreviations, internal names for external concepts, and any terms that are used differently here than in the wider industry. -->

| Term | Definition |
|------|-----------|
| <!-- FILL: e.g. **Fulfillment** --> | <!-- FILL: e.g. The process of picking, packing, and shipping an order. In this codebase, managed by the `FulfillmentService`. --> |
| <!-- FILL: e.g. **Shadow DB** --> | <!-- FILL: e.g. A temporary database Prisma creates to calculate migration diffs. See Prisma docs. --> |
| <!-- FILL: e.g. **Workspace** --> | <!-- FILL: e.g. The top-level multi-tenant container. One workspace = one customer company. --> |
| <!-- FILL: e.g. **Job** vs **Task** --> | <!-- FILL: e.g. A "Job" is a unit of work on the queue (BullMQ). A "Task" is a user-facing to-do item in the product. Different concepts, similar names — be careful. --> |

---

## 19. Quick Links

<!-- FILL: Add links to everything a developer needs bookmarked. Use [[wikilinks]] for internal docs that exist in this Obsidian vault, and standard markdown links for external URLs. -->

### Internal Docs

- [[<!-- FILL: e.g. API Changelog -->]]
- [[<!-- FILL: e.g. Database Schema -->]]
- [[<!-- FILL: e.g. Deployment Runbook -->]]
- [[<!-- FILL: e.g. On-Call Playbook -->]]

### Repository

- [GitHub Repo](<!-- FILL: https://github.com/org/repo -->)
- [Open Issues](<!-- FILL: https://github.com/org/repo/issues -->)
- [Pull Requests](<!-- FILL: https://github.com/org/repo/pulls -->)

### External Services & Dashboards

- [CI/CD Pipeline](<!-- FILL: e.g. https://github.com/org/repo/actions -->)
- [Production Dashboard](<!-- FILL: e.g. Datadog / Grafana URL -->)
- [Error Tracking](<!-- FILL: e.g. Sentry project URL -->)
- [Staging Environment](<!-- FILL: e.g. https://staging.example.com -->)
- [Production Environment](<!-- FILL: e.g. https://example.com -->)
- [API Docs](<!-- FILL: e.g. https://api.example.com/docs (Swagger / Redoc) -->)
- [Design System / Figma](<!-- FILL: Figma file URL -->)

### Key Files (direct links in editor)

- `<!-- FILL: src/config/index.ts -->` — typed config object
- `<!-- FILL: src/api/router.ts -->` — all route registrations
- `<!-- FILL: prisma/schema.prisma -->` — database schema
- `<!-- FILL: .github/workflows/ci.yml -->` — CI pipeline definition
- `<!-- FILL: docker-compose.yml -->` — local dev infrastructure

---

_Generated by `/summarize` on {{DATE}}. Re-run the command after major refactors to keep this document current._
