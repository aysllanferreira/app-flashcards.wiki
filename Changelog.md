# Changelog

One entry per shipped change, newest first. Each entry links its issue, PR and archived OpenSpec change.

## 2026-10-12: Decks and cards: create, edit, delete and list decks and notes, with a rebuilt web app (in review)

- **Issue**: [#60](https://github.com/aysllanferreira/app-flashcards/issues/60) (sub-issues [#61](https://github.com/aysllanferreira/app-flashcards/issues/61)–[#66](https://github.com/aysllanferreira/app-flashcards/issues/66)) · **PR**: [#73](https://github.com/aysllanferreira/app-flashcards/pull/73), awaiting squash-merge (sub-PRs [#67](https://github.com/aysllanferreira/app-flashcards/pull/67), [#68](https://github.com/aysllanferreira/app-flashcards/pull/68), [#69](https://github.com/aysllanferreira/app-flashcards/pull/69), [#70](https://github.com/aysllanferreira/app-flashcards/pull/70), [#71](https://github.com/aysllanferreira/app-flashcards/pull/71), [#72](https://github.com/aysllanferreira/app-flashcards/pull/72)) · **OpenSpec change**: `add-decks-and-cards`
- **Design first**: an HTML prototype in the "Paper" direction (Fraunces, Geist, warm neutrals, terracotta for due, green for new), approved by the user before any screen was built; its tokens became the app's theme.
- **Web foundation**: Tailwind v4 and shadcn/ui, a light / dark / system theme with no flash, a responsive shell (sidebar from 1024 px, sheet on phones), Clerk themed from the same tokens, a typed API client generated from `openapi.json`, and Playwright at 375 px and 1280 px.
- **API**: `GET/POST /decks`, `GET/PATCH/DELETE /decks/{id}` (counts with subdecks, cycle-safe moves, a delete that also removes notes left with no cards), `GET /note-types`, notes CRUD with card generation, and `GET /cards` (keyset paging) plus `PATCH /cards/{id}` to move a card. **Data model**: no change.
- **`packages/card-templates`**, the first shared workspace package: template rendering with cloze, card generation and an HTML sanitizer that needs no DOM, used by the API to generate cards and by the web app for its live preview.
- **Screens**: the deck list, deck page, note editor (Tiptap, a Cloze action, a live card preview in a sandboxed iframe) and card browser, signed-in only. Checked by signed-in Playwright flows, overflow and axe scans in both themes and widths, and screenshots reviewed by the user.
- **Conventions** in `CLAUDE.md` ("Web (apps/web)", "Design", "Shared packages"), OpenSpec rules for UI impact and UI tasks, and a new web README.
- **System design**: [8. API structure](Architecture#8-api-structure) updated; new "Shared code", "Web UI" and "Note content" decisions. New specs `deck-management`, `note-management`, `card-templates`, `web-ui-foundation` and `web-deck-screens`; `api-openapi-contract`, `monorepo-workspace` and `web-authentication` updated.

## 2026-10-12: Auth on the API: Clerk session tokens, first-request provisioning and Clerk webhook sync

- **Issue**: [#48](https://github.com/aysllanferreira/app-flashcards/issues/48) (sub-issues [#49](https://github.com/aysllanferreira/app-flashcards/issues/49)–[#53](https://github.com/aysllanferreira/app-flashcards/issues/53)) · **PR**: [#59](https://github.com/aysllanferreira/app-flashcards/pull/59) (sub-PRs [#54](https://github.com/aysllanferreira/app-flashcards/pull/54), [#55](https://github.com/aysllanferreira/app-flashcards/pull/55), [#56](https://github.com/aysllanferreira/app-flashcards/pull/56), [#57](https://github.com/aysllanferreira/app-flashcards/pull/57), [#58](https://github.com/aysllanferreira/app-flashcards/pull/58)) · **OpenSpec change**: `2026-10-12-add-api-auth`
- **Every API route needs a Clerk session token** unless it is `@Public()` (health, docs, the webhook). A global guard verifies it without a network call (`CLERK_JWT_KEY`), checks its `azp` against `WEB_ORIGIN`, and answers 401 otherwise. CORS allows only `WEB_ORIGIN`.
- **Accounts are provisioned exactly once**, on the first authenticated request or on Clerk's `user.created`, whichever comes first: the user, a "Default" deck preset and the stock note types, in one transaction. The dev seed uses the same code.
- **`GET /me`** returns the caller's account; **`POST /webhooks/clerk`** verifies the Svix signature and handles `user.created`, `user.updated` (email) and `user.deleted` (cascading delete). Replays are safe.
- **The web app calls the API** server-side with the session token (`apiFetch`, `API_URL`) and shows the signed-in account on `/`, with a fallback when the API is down.
- **Contract**: a bearer security scheme on every non-public operation, 401 documented, `security-defined` lint back on. **Data model**: no change.
- **Tests never call Clerk**: they sign session tokens and Svix webhooks locally. A live check against Clerk's development instance went through a tunnel.
- **Conventions** in `CLAUDE.md` (API, "Auth"), a proposal rule that endpoints are stated as public or authenticated, and Auth and local-webhook sections in the API README.
- **System design**: new [9. User sync flow](Architecture#9-user-sync-flow); [3. Study session flow](Architecture#3-study-session-flow) and [8. API structure](Architecture#8-api-structure) updated. New specs `api-authentication` and `clerk-user-sync`; `api-module-structure`, `api-openapi-contract`, `web-authentication` and `database-tooling` updated.

## 2026-10-12: Data layer: Postgres in Docker, Drizzle migrations and an Anki-style schema

- **Issue**: [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) (sub-issues [#37](https://github.com/aysllanferreira/app-flashcards/issues/37)–[#41](https://github.com/aysllanferreira/app-flashcards/issues/41)) · **PR**: [#47](https://github.com/aysllanferreira/app-flashcards/pull/47) (sub-PRs [#42](https://github.com/aysllanferreira/app-flashcards/pull/42), [#43](https://github.com/aysllanferreira/app-flashcards/pull/43), [#44](https://github.com/aysllanferreira/app-flashcards/pull/44), [#45](https://github.com/aysllanferreira/app-flashcards/pull/45), [#46](https://github.com/aysllanferreira/app-flashcards/pull/46)) · **OpenSpec change**: `2026-10-12-add-data-layer`
- **Content model as in Anki**: note types with stable-key fields and card templates, notes holding field values, and cards (one per template or cloze deletion) carrying the FSRS scheduling state. The built-in Basic, Basic (and reversed card) and Cloze note types are copied into each account.
- **13 tables** in three Drizzle migrations: `users`, `deck_presets`, nested `decks`, `note_types`, `note_type_fields`, `card_templates`, `notes`, `cards`, `review_logs`, `media`, `note_media`, `tts_clips` and `import_jobs`.
- **Ownership enforced by the database**: every user-owned row has `user_id`, required references are composite foreign keys `(x_id, user_id)`, and "in use" references are NO ACTION. IDs are UUIDv7.
- **Local Postgres 18** in Docker (`docker compose up -d --wait db`) with a `flashcards_test` database. `DATABASE_URL` defaults to it outside production.
- **Tooling**: `db:generate`, `db:migrate` and `db:seed` (10,000 cards across every state), plus a database test suite inside `pnpm --filter api test` (30 tests). `EXPLAIN` shows both study queues on their partial indexes.
- **Conventions** recorded in `CLAUDE.md` ("Database") and `openspec/config.yaml`: proposals now state their data model impact.
- **System design**: [6. Data model](Architecture#6-data-model) redrawn; flows 3, 4 and 5 and [8. API structure](Architecture#8-api-structure) updated. New specs `data-model` and `database-tooling`; `api-module-structure` updated.

## 2026-10-12: API foundation: feature modules, Zod validation and an OpenAPI contract

- **Issue**: [#23](https://github.com/aysllanferreira/app-flashcards/issues/23) (sub-issues [#24](https://github.com/aysllanferreira/app-flashcards/issues/24)–[#28](https://github.com/aysllanferreira/app-flashcards/issues/28)) · **PR**: [#35](https://github.com/aysllanferreira/app-flashcards/pull/35) (sub-PRs [#30](https://github.com/aysllanferreira/app-flashcards/pull/30), [#31](https://github.com/aysllanferreira/app-flashcards/pull/31), [#32](https://github.com/aysllanferreira/app-flashcards/pull/32), [#33](https://github.com/aysllanferreira/app-flashcards/pull/33), [#34](https://github.com/aysllanferreira/app-flashcards/pull/34)) · **OpenSpec change**: `2026-10-12-add-api-foundation`
- First change delivered as sub-issues through an integration branch (`feat/nestjs-setup`).
- `apps/api` is organized into feature modules in `src/modules/<name>/` (enforced by an architecture test). `GET /health` replaces the starter's `GET /`, and `NODE_ENV`, `PORT` and `SWAGGER_UI` are validated with Zod at startup.
- Requests are validated and responses shaped with Zod through Nest 12's built-in Standard Schema support (no `class-validator` or `nestjs-zod`).
- Swagger UI at `/docs` and JSON at `/docs-json` (off in production unless `SWAGGER_UI=true`), with the URLs logged at startup.
- The OpenAPI 3.1 contract is committed as `apps/api/openapi.json` (`pnpm --filter api openapi`), with a drift test, Redocly lint and a hook against hand-edits.
- Conventions recorded in `CLAUDE.md` ("API (apps/api)") and `openspec/config.yaml`.
- New diagram [8. API structure](Architecture#8-api-structure); new specs `api-module-structure`, `api-request-validation`, `api-openapi-contract`.

## 2026-10-12: Sub-issues delivered through an integration branch

- **Issue**: [#22](https://github.com/aysllanferreira/app-flashcards/issues/22) · **PR**: [#29](https://github.com/aysllanferreira/app-flashcards/pull/29) · **OpenSpec change**: `2026-10-12-support-sub-issue-delivery`
- Large changes can now ship as a parent issue with sub-issues (`gh issue create --parent`), one OpenSpec change on the parent (`Issue: #P` plus a `Sub-issues:` line), and one task group per sub-issue that ends by opening a PR into the integration branch and stopping until the owner merges it.
- Sub-PRs use `Refs #S`; the final PR into `dev` lists `Closes` for the parent and every sub-issue. Archive waits for every sub-issue's criteria.
- Updated `CLAUDE.md`, `openspec/config.yaml`, the PR template and the `issue-driven-workflow` spec. One issue with one PR stays the default.
- No diagram changed.

## 2026-10-12: Clerk authentication in the web app

- **Issue**: [#13](https://github.com/aysllanferreira/app-flashcards/issues/13) · **PR**: [#21](https://github.com/aysllanferreira/app-flashcards/pull/21) · **OpenSpec change**: `2026-10-12-add-clerk-auth-web`
- `apps/web` signs users up, in and out with Clerk (`@clerk/nextjs`): `ClerkProvider` in the root layout and `clerkMiddleware()` in `proxy.ts`, with every route still public.
- In-app `/sign-in` and `/sign-up` pages, and a header that shows "Sign in" and "Sign up" when signed out and the user menu when signed in.
- `apps/web/.env.example` lists the two Clerk keys (values stay in the gitignored `.env.local`), and `turbo.json` declares them for `build`.
- No diagram changed: this delivers steps 1 and 2 of [3. Study session flow](Architecture#3-study-session-flow).

## 2026-10-12: Diagrams edited only through the Excalidraw+ MCP

- **Issue**: [#17](https://github.com/aysllanferreira/app-flashcards/issues/17) · **PR**: [#20](https://github.com/aysllanferreira/app-flashcards/pull/20) · **OpenSpec change**: `2026-10-12-require-excalidraw-mcp-for-diagrams`
- Every diagram is edited only in its Excalidraw+ scene (`NN-name` in the `app-flashcards` collection) through the Excalidraw+ MCP, checked with a screenshot, and the repo `NN-name.excalidraw` and `NN-name.png` are exported from that scene. The diagram files are never hand-edited or rendered locally.
- A Claude Code `PreToolUse` hook blocks direct `Edit`/`Write` on `system-design/*.excalidraw` and `*.png`.
- No diagram changed.

## 2026-10-12: Per-app versioning

- **Issue**: [#12](https://github.com/aysllanferreira/app-flashcards/issues/12) · **PRs**: [#14](https://github.com/aysllanferreira/app-flashcards/pull/14), [#15](https://github.com/aysllanferreira/app-flashcards/pull/15), [#16](https://github.com/aysllanferreira/app-flashcards/pull/16), [#18](https://github.com/aysllanferreira/app-flashcards/pull/18), [#19](https://github.com/aysllanferreira/app-flashcards/pull/19) · **OpenSpec change**: `2026-10-12-add-app-versioning`
- `api` and `web` get independent Semantic Versions, stored only as git tags (`<app>@X.Y.Z`) with GitHub Releases. The `versioning` workflow tags each app that `turbo ls --affected` reports on a push to `dev` (`<app>@X.Y.Z-dev.N`, bump from the commit type) and promotes it on a push to `main`.
- Release PRs `dev -> main` are now merged with a merge commit; feature PRs stay squash-only. Enforced by the `dev` and `main` rulesets.
- First release: [`api@0.1.0`](https://github.com/aysllanferreira/app-flashcards/releases/tag/api%400.1.0) and [`web@0.1.0`](https://github.com/aysllanferreira/app-flashcards/releases/tag/web%400.1.0) ([#18](https://github.com/aysllanferreira/app-flashcards/pull/18)).
- `07-cicd` gained a versioning lane; see [Architecture](Architecture#7-cicd).

## 2026-10-12: System design as source of truth + GitHub Wiki

- **Issue**: [#9](https://github.com/aysllanferreira/app-flashcards/issues/9) · **PR**: [#11](https://github.com/aysllanferreira/app-flashcards/pull/11) · **OpenSpec change**: `2026-10-11-enforce-system-design-source-of-truth`
- `system-design/` became the source of truth that every OpenSpec phase checks, and every change now ends by updating this wiki.

## 2026-10-12: MVP system design

- **Issue**: [#8](https://github.com/aysllanferreira/app-flashcards/issues/8) · **PR**: [#10](https://github.com/aysllanferreira/app-flashcards/pull/10) · **OpenSpec change**: none (produced in explore)
- Added seven diagrams to [`system-design/`](https://github.com/aysllanferreira/app-flashcards/tree/dev/system-design) as PNG + editable `.excalidraw` pairs: system context, AWS architecture, study session flow, media upload flow, async jobs, data model and CI/CD.
- Added `system-design/README.md` with the decisions, accepted trade-offs and open questions. See [Architecture](Architecture).

## 2026-10-11: Turborepo monorepo

- **Issue**: [#1](https://github.com/aysllanferreira/app-flashcards/issues/1) · **PR**: [#7](https://github.com/aysllanferreira/app-flashcards/pull/7) · **OpenSpec change**: `2026-10-11-setup-turborepo-monorepo`
- Set up a Turborepo + pnpm workspaces monorepo with a Next.js web app (`apps/web`) and a NestJS API (`apps/api`).
- Root `pnpm dev`, `build`, `lint` and `test`; web on port 3000, API on 3001.

## 2026-10-11: Git hooks

- **Issue**: [#5](https://github.com/aysllanferreira/app-flashcards/issues/5) · **PR**: [#6](https://github.com/aysllanferreira/app-flashcards/pull/6) · **OpenSpec change**: `2026-10-11-setup-husky-commitlint`
- Husky runs commitlint (Conventional Commits) on every commit and blocks local pushes to `dev` and `main`.

## 2026-10-11: Issue-driven OpenSpec workflow

- **Issue**: [#2](https://github.com/aysllanferreira/app-flashcards/issues/2) · **PRs**: [#3](https://github.com/aysllanferreira/app-flashcards/pull/3), [#4](https://github.com/aysllanferreira/app-flashcards/pull/4) · **OpenSpec change**: `2026-10-11-enforce-issue-driven-workflow`
- GitHub issues became the single source of truth for every change, with a fixed issue format, approval rules and per-phase rules.
- `dev` became the default branch; squash merges only; issue and PR templates added.

---
_Last updated: 2026-10-12 by `add-decks-and-cards` ([#60](https://github.com/aysllanferreira/app-flashcards/issues/60))_
