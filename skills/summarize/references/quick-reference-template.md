---
tags: [quick-reference, {{PROJECT_NAME}}, cheat-sheet]
links: [[CODEBASE_ARCHITECTURE]]
updated: {{DATE}}
---

# {{PROJECT_NAME}} — Quick Reference

## TL;DR
- **What it is:** {{ONE_LINE_DESCRIPTION}}
- **Run it:** `{{PRIMARY_RUN_COMMAND}}`
- **Key moving parts:** {{KEY_COMPONENTS_BRIEF}}

---

## Stack at a Glance

| Category    | Technology              |
|-------------|-------------------------|
| Frontend    | {{FRONTEND_TECH}}       |
| Backend     | {{BACKEND_TECH}}        |
| Database    | {{DATABASE_TECH}}       |
| Auth        | {{AUTH_TECH}}           |
| Infra/CI    | {{INFRA_TECH}}          |
| Package Mgr | {{PACKAGE_MANAGER}}     |

---

## Run It Locally

1. `{{CLONE_COMMAND}}`
2. `{{INSTALL_COMMAND}}` — install dependencies
3. `cp {{ENV_EXAMPLE}} {{ENV_FILE}}` — copy env template and fill in secrets
4. `{{DB_SETUP_COMMAND}}` — set up / migrate database
5. `{{DEV_SERVER_COMMAND}}` — start dev server → http://localhost:{{PORT}}

---

## Key Files & Where to Find Things

| If you want to...              | Look in...                        |
|--------------------------------|-----------------------------------|
| Add a new API route            | `{{API_ROUTES_PATH}}`             |
| Change the data model / schema | `{{MODELS_PATH}}`                 |
| Edit UI components             | `{{COMPONENTS_PATH}}`             |
| Update environment config      | `{{CONFIG_PATH}}`                 |
| Add or edit tests              | `{{TESTS_PATH}}`                  |
| Change deployment config       | `{{DEPLOY_PATH}}`                 |
| Find shared utilities          | `{{UTILS_PATH}}`                  |

---

## Key Commands

| Command                        | What it does                      |
|--------------------------------|-----------------------------------|
| `{{DEV_COMMAND}}`              | Start dev server with hot reload  |
| `{{TEST_COMMAND}}`             | Run full test suite               |
| `{{TEST_WATCH_COMMAND}}`       | Run tests in watch mode           |
| `{{LINT_COMMAND}}`             | Lint and format check             |
| `{{LINT_FIX_COMMAND}}`         | Auto-fix lint issues              |
| `{{BUILD_COMMAND}}`            | Production build                  |
| `{{MIGRATE_COMMAND}}`          | Run database migrations           |
| `{{SEED_COMMAND}}`             | Seed database with sample data    |

---

## Architecture in One Diagram

```mermaid
{{ARCHITECTURE_DIAGRAM}}
```

---

## Common Workflows

### 1. Add a new feature
1. Branch: `git checkout -b feat/{{FEATURE_NAME}}`
2. Edit relevant files in `{{FEATURE_PATH}}`
3. Add/update tests in `{{TESTS_PATH}}`
4. `{{LINT_COMMAND}}` — ensure code quality
5. `{{TEST_COMMAND}}` — confirm tests pass
6. Open PR → request review from `{{REVIEW_TEAM}}`

### 2. Run tests
1. `{{TEST_COMMAND}}` — full suite
2. `{{TEST_SINGLE_COMMAND}} <file>` — single file
3. Check coverage: `{{COVERAGE_COMMAND}}`

### 3. Update the database schema
1. Edit model in `{{MODELS_PATH}}`
2. Generate migration: `{{GENERATE_MIGRATION_COMMAND}}`
3. Review generated migration file in `{{MIGRATIONS_PATH}}`
4. Apply: `{{MIGRATE_COMMAND}}`

### 4. Deploy
1. Merge PR to `{{DEPLOY_BRANCH}}`
2. CI runs: `{{CI_STEPS}}`
3. Deployment to `{{DEPLOY_ENV}}` is {{DEPLOY_MODE}} (auto/manual)
4. Monitor at `{{MONITORING_URL}}`

### 5. Debug a failing request
1. Check logs: `{{LOG_COMMAND}}`
2. Reproduce locally — see "Run It Locally" above
3. Breakpoints / debug server: `{{DEBUG_COMMAND}}`

---

## Gotchas

- **{{GOTCHA_1_TITLE}}:** {{GOTCHA_1_DETAIL}}
- **{{GOTCHA_2_TITLE}}:** {{GOTCHA_2_DETAIL}}
- **{{GOTCHA_3_TITLE}}:** {{GOTCHA_3_DETAIL}}
- **{{GOTCHA_4_TITLE}}:** {{GOTCHA_4_DETAIL}}
- **{{GOTCHA_5_TITLE}}:** {{GOTCHA_5_DETAIL}}

---

## Who to Ask

| Area              | Owner / Team                   | Contact                       |
|-------------------|-------------------------------|-------------------------------|
| Frontend          | {{FRONTEND_OWNER}}            | {{FRONTEND_CONTACT}}          |
| Backend / API     | {{BACKEND_OWNER}}             | {{BACKEND_CONTACT}}           |
| Database / Infra  | {{INFRA_OWNER}}               | {{INFRA_CONTACT}}             |
| Auth / Security   | {{SECURITY_OWNER}}            | {{SECURITY_CONTACT}}          |
| On-call / General | {{ONCALL_OWNER}}              | {{ONCALL_CONTACT}}            |
