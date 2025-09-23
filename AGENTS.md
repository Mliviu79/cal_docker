# Repository Guidelines

## Project Structure & Module Organization
The root contains Docker assets (`Dockerfile`, `docker-compose.yaml`, `env.env`) that mirror production infrastructure. All application code lives in `calcom/`, which is a Yarn workspaces monorepo. Within it, `apps/` holds Next.js frontends and API proxies, `packages/` contains shared UI, config, and Prisma schema (`packages/prisma/`), `tests/` keeps cross-package integration suites, and `docs/` plus `scripts/` host developer reference material. Cloud deploy recipes sit in `calcom/infra/`, and sample integrations are in `calcom/example-apps/`.

## Build, Test, and Development Commands
From `calcom/`, run `yarn dev` for the main web app or `yarn dev:all` to launch web, website, and console together through Turbo. `yarn build` creates production bundles, while `yarn lint` / `yarn lint:fix` apply the shared ESLint preset. Format code with `yarn format`. Database work flows through Prisma helpers: `yarn db-deploy` migrates and `yarn db-seed` loads fixtures.

## Coding Style & Naming Conventions
Prettier (configured in `packages/config/prettier-preset.js`) enforces double quotes, 110-character lines, trailing commas, `bracketSameLine`, and import sorting via `@trivago/prettier-plugin-sort-imports` plus the Tailwind plugin—run `yarn format` before committing. ESLint rules come from the same config package; fix findings locally. TypeScript modules prefer PascalCase directories. Repository classes should be named `Prisma<Entity>Repository.ts`, services `<Entity>Service.ts`, and imports should follow aliases such as `@calcom/...`, `@lib/...`, and `~/...`.

## Testing Guidelines
`yarn test` executes Vitest unit and component suites; add specs alongside code using `*.test.ts(x)` naming. End-to-end flows rely on Playwright—`yarn e2e` runs the web suite and accepts `--grep` for scoping. Seed the database beforehand with `yarn db-seed`, and keep reusable fixtures under `tests/` or package-level `__mocks__`. Document any uncovered paths in the PR checklist.

## Commit & Pull Request Guidelines
Local history follows Conventional Commit prefixes (`fix:`, `feat:`, `chore:`). Keep subjects short and imperative. Open PRs once an issue is approved, explain the intent, link tickets using `Closes #123`, and note how you tested. Include screenshots or recordings for UI work and call out schema or env changes. Ensure CI (build, lint, tests) is green before requesting review.

## Environment & Security Tips
Copy `calcom/.env.example` before first run and verify it with `yarn env-check:common`. For collaboration, prefer Infisical-managed secrets and avoid committing `.env*` files or generated credentials.
