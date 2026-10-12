# Decisions

A log of the decisions that shape the project: what was decided, why, and where it was recorded. Newest first. Dates are UTC.

## Workflow and repository

| Date | Decision | Why | Link |
|---|---|---|---|
| 2026-10-12 | Large changes may ship as a parent issue with sub-issues, delivered through an integration branch: one OpenSpec change on the parent, sub-PRs into the integration branch with `Refs #S`, and one final PR into `dev` with `Closes` for the parent and every sub-issue. One issue with one PR stays the default | One huge PR is hard to review and has no checkpoints; `Closes` only fires on merges into `dev`, so sub-PRs must use `Refs`; one squash into `dev` keeps one version bump per feature | [#22](https://github.com/aysllanferreira/app-flashcards/issues/22) |
| 2026-10-12 | Diagrams are edited only in their Excalidraw+ scene through the Excalidraw+ MCP, and the repo `.excalidraw`/`.png` are exported from it; a Claude Code hook blocks direct edits (replaces the "any Excalidraw tool" rule from [#9](https://github.com/aysllanferreira/app-flashcards/issues/9)) | Editing the repo JSON in [#12](https://github.com/aysllanferreira/app-flashcards/issues/12) left the Excalidraw+ scene stale; one editing surface keeps both copies in sync | [#17](https://github.com/aysllanferreira/app-flashcards/issues/17) |
| 2026-10-12 | Version `api` and `web` independently with a small in-repo tool: turbo picks affected apps, the commit type picks the bump, git tags hold the state; `main` promotes dev versions | Changesets needs a file per PR plus a version PR; release-please gives no per-merge dev versions; semantic-release filters by path and recalculates on `main`. Tags need no bot commits, so no ruleset bypass | [#12](https://github.com/aysllanferreira/app-flashcards/issues/12) |
| 2026-10-12 | Release PRs `dev -> main` use a merge commit; feature PRs stay squash-only (partly replaces the squash-only rule from [#2](https://github.com/aysllanferreira/app-flashcards/issues/2)) | With squash, `main` never contains `dev`'s commits, so every release PR would re-list all history | [#12](https://github.com/aysllanferreira/app-flashcards/issues/12) |
| 2026-10-12 | Every change ends by updating this GitHub Wiki | Keep the roadmap, status and documentation browsable and current | [#9](https://github.com/aysllanferreira/app-flashcards/issues/9) |
| 2026-10-12 | `system-design/` is the source of truth for architecture | Stop diagrams going stale as changes land | [#9](https://github.com/aysllanferreira/app-flashcards/issues/9) |
| 2026-10-11 | Husky + commitlint; local pushes to `dev` and `main` blocked | Enforce Conventional Commits and the PR-only flow | [#5](https://github.com/aysllanferreira/app-flashcards/issues/5) |
| 2026-10-11 | Turborepo + pnpm workspaces monorepo (`apps/web`, `apps/api`) | One repo, shared tooling, cached builds | [#1](https://github.com/aysllanferreira/app-flashcards/issues/1) |
| 2026-10-11 | GitHub issues gate all OpenSpec work; `dev` default branch, squash merges only | Single source of truth for why work exists and when it's done | [#2](https://github.com/aysllanferreira/app-flashcards/issues/2) |

## Web app

| Date | Decision | Why | Link |
|---|---|---|---|
| 2026-10-12 | Sign-in and sign-up are in-app pages (`/sign-in`, `/sign-up`), not Clerk's hosted Account Portal | Users stay on the app's domain, and later `auth.protect()` redirects land on our own pages, which can be themed | [#13](https://github.com/aysllanferreira/app-flashcards/issues/13) |
| 2026-10-12 | Every route stays public until the first user-owned page exists | Nothing to protect yet; protection is added per page with `auth.protect()` | [#13](https://github.com/aysllanferreira/app-flashcards/issues/13) |
| 2026-10-12 | Sign-in/up URLs are set in code (`ClerkProvider` props); only the two Clerk keys are environment variables, declared in `turbo.json` `build.env` | Routing isn't per-environment config; declaring the keys lets them through Turborepo's strict env mode in CI/Amplify and invalidates the build cache when they change | [#13](https://github.com/aysllanferreira/app-flashcards/issues/13) |
| 2026-10-12 | **Pages with a user's own data require sign-in** (`/decks`, `/notes`, `/cards`, protected in `proxy.ts`); `/`, `/sign-in` and `/sign-up` stay public, and a signed-in `/` goes to `/decks` | The first user-owned pages arrived; this replaces "every route stays public" | [#65](https://github.com/aysllanferreira/app-flashcards/issues/65) |
| 2026-10-12 | **Tailwind v4 and shadcn/ui** with the **"Paper"** design tokens (Fraunces, Geist, warm neutrals, terracotta due, green new), light / dark / system, every screen at 375 px and 1280 px | One component library and one token source; the direction was chosen from three proposals and approved as an HTML prototype before any screen was built | [#61](https://github.com/aysllanferreira/app-flashcards/issues/61), [#62](https://github.com/aysllanferreira/app-flashcards/issues/62) |
| 2026-10-12 | **UI work starts from an approved prototype** under `design/<change>/`, and the PR embeds screenshots the user reviews against it | Design is settled before code, and the review compares like with like | [#61](https://github.com/aysllanferreira/app-flashcards/issues/61), [#66](https://github.com/aysllanferreira/app-flashcards/issues/66) |
| 2026-10-12 | **The browser never calls the API**: Server Components read and Server Actions write, with the session token, through a client typed from `openapi.json` | The token and API URL stay off the client, no CORS for the web app, and the web app can't drift from the contract | [#62](https://github.com/aysllanferreira/app-flashcards/issues/62), [#65](https://github.com/aysllanferreira/app-flashcards/issues/65) |
| 2026-10-12 | **Signed-in browser tests sign in as a Clerk test user** of the development instance (by email, no password); everything else still never calls Clerk | Real sign-in is the only way to test the signed-in screens end to end; the tests skip without the test user | [#65](https://github.com/aysllanferreira/app-flashcards/issues/65) |

## API

| Date | Decision | Why | Link |
|---|---|---|---|
| 2026-10-12 | Request and response shapes are **Zod schemas validated through Nest 12's built-in Standard Schema support**, not `class-validator`/`class-transformer` or `nestjs-zod` | One schema gives the type, validation, response shape and OpenAPI schema; `nestjs-zod` doesn't support Nest 12 and `class-transformer` has had no release since 2022 | [#23](https://github.com/aysllanferreira/app-flashcards/issues/23) |
| 2026-10-12 | The **OpenAPI 3.1 contract is generated from the code and committed** as `apps/api/openapi.json`, with a drift test and Redocly lint; Swagger UI is off in production unless `SWAGGER_UI=true` | The contract is reviewable in PRs and can't drift from the code or lose documentation | [#23](https://github.com/aysllanferreira/app-flashcards/issues/23) |
| 2026-10-12 | API code is organized as **feature modules in `src/modules/<name>/`**, with cross-cutting code in `src/config`, `src/common` and `src/openapi`, enforced by an architecture test | A predictable home for every MVP feature, without per-module ports and adapters | [#23](https://github.com/aysllanferreira/app-flashcards/issues/23) |
| 2026-10-12 | Only body and response schemas get a component `id`; query and path-parameter schemas never do | `@nestjs/swagger` 12.0.2 doesn't expand a named query schema into parameters; Redocly's `no-unused-components` catches the mistake | [#26](https://github.com/aysllanferreira/app-flashcards/issues/26) |

## Auth

| Date | Decision | Why | Link |
|---|---|---|---|
| 2026-10-12 | **Accounts are provisioned on the first request**: one shared `ensureUser` creates the user, the "Default" preset and the stock note types exactly once, from either the first authenticated request or Clerk's `user.created` | Sign-up never waits on an asynchronous, retried webhook, and local development works without a tunnel; `INSERT ... ON CONFLICT DO NOTHING` in one transaction keeps it exactly-once | [#48](https://github.com/aysllanferreira/app-flashcards/issues/48) |
| 2026-10-12 | **Email updates and deletes come only from Clerk `user.*` webhooks**, verified by their Svix signature; handlers are idempotent instead of recording `svix-id`s | Clerk is the source of truth for accounts; the session token carries no email; Svix retries, so replays must be harmless | [#48](https://github.com/aysllanferreira/app-flashcards/issues/48) |
| 2026-10-12 | **Every route needs a session token unless `@Public()`**; the same decorator makes the OpenAPI operation `security: []` | New routes are protected by default, and the contract states each operation's security | [#48](https://github.com/aysllanferreira/app-flashcards/issues/48) |
| 2026-10-12 | **Networkless token verification** with `CLERK_JWT_KEY` (`CLERK_SECRET_KEY` as fallback), and **one `WEB_ORIGIN` list for both CORS and the token's `azp`** | No call to Clerk per request; one setting names the web app's origins, so the browser policy and the token check can't disagree | [#48](https://github.com/aysllanferreira/app-flashcards/issues/48) |

## Content and cards

| Date | Decision | Why | Link |
|---|---|---|---|
| 2026-10-12 | **Notes are what users write; cards are derived**: one card per template whose front renders non-empty, one per cloze number. Editing a note can add cards but never deletes one; deleting a card from the UI deletes its note | Anki's model, so imports keep their structure; never deleting on edit keeps review history | [#60](https://github.com/aysllanferreira/app-flashcards/issues/60) |
| 2026-10-12 | **Deleting a deck also deletes the notes left with no cards**, in one transaction; deck writes take a per-user advisory lock | Notes have no `deck_id`, so a cascade alone would leave orphans; the lock stops two concurrent moves from creating a cycle | [#63](https://github.com/aysllanferreira/app-flashcards/issues/63) |
| 2026-10-12 | **One shared package, `card-templates`**, for rendering, card generation and sanitizing, used by the API and the web app | The rules must be identical on both sides and are tested once; it's the first workspace package under `packages/` | [#64](https://github.com/aysllanferreira/app-flashcards/issues/64) |
| 2026-10-12 | **Field HTML is limited to bold, italic, underline and line breaks** and sanitized on every write and before display; template HTML renders only in a sandboxed iframe | Safe to render, and ready for imported note types whose templates we don't control | [#64](https://github.com/aysllanferreira/app-flashcards/issues/64), [#65](https://github.com/aysllanferreira/app-flashcards/issues/65) |
| 2026-10-12 | **The card browser pages with a keyset cursor**, sorting timestamps at millisecond precision | Offset paging skips or repeats rows as cards change; Postgres keeps microseconds that a JavaScript date can't round-trip | [#64](https://github.com/aysllanferreira/app-flashcards/issues/64) |

## Data layer

| Date | Decision | Why | Link |
|---|---|---|---|
| 2026-10-12 | Content is modeled as in Anki: **note types** (fields with stable keys, card templates), **notes** (field values) and **cards** (one per template or cloze deletion). The built-in note types are copied into each user's account | Reversed cards, cloze, user-defined note types and faithful `.apkg` imports need no rewrite of `cards`; renaming or reordering fields never rewrites notes | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) |
| 2026-10-12 | **FSRS only**: the scheduling state lives on `cards`, and `review_logs` records the state before and after every review | Anki's default scheduler since 23.10; full history lets FSRS be tuned per user and a review be undone, and history not recorded can't be recovered | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) |
| 2026-10-12 | **Drizzle 0.45** (pinned exactly, not the 1.0 RC) with SQL migrations generated by `drizzle-kit`, reviewed and committed; never `drizzle-kit push` | TypeScript tables fit the per-module `schema/` folders and every schema change is reviewable SQL; the 1.0 RC hadn't had a tagged release in months, and `drizzle-kit up` makes the later upgrade cheap | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) |
| 2026-10-12 | Shared decks will be **copied on subscribe**, as in Anki | Every row keeps one owner, so permissions stay `WHERE user_id = me`; author updates can reach copies later through an upstream link | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) |
| 2026-10-12 | **UUIDv7 ids** from the app (`uuidv7()` as the database default); **ownership in the database**: `user_id` on every user-owned row, composite foreign keys `(x_id, user_id)`, NO ACTION for "in use" references | Time-ordered ids keep large indexes compact and are known before insert; the database itself stops cross-user references, and the same column is the hook for row-level security or sharding | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) |
| 2026-10-12 | **Postgres 18 in Docker** for local development and tests (`compose.yaml`, a separate `flashcards_test` database); Neon is set up with the AWS environment | One command gives a database that can be wiped freely; tests never touch the app database | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) |

## Architecture (MVP)

Recorded in the [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#decisions) by [#8](https://github.com/aysllanferreira/app-flashcards/issues/8).

| Date | Decision | Why |
|---|---|---|
| 2026-10-12 | Next.js on **AWS Amplify Hosting** | Managed SSR hosting and builds from git |
| 2026-10-12 | NestJS `api` + `worker` on **one EC2 instance** with Docker Compose | Cheapest way to run NestJS for an MVP; one image, two commands |
| 2026-10-12 | **NGINX + Let's Encrypt** on the instance, Elastic IP, **no ALB** | Saves the ALB cost; SG allows 80/443 only, SSH replaced by SSM |
| 2026-10-12 | **Neon Postgres** in prod, **Postgres in Docker (OrbStack)** locally | Serverless Postgres with branching, nothing to operate |
| 2026-10-12 | **Clerk** for auth, JWTs verified against cached JWKS, user sync by webhook | Hosted sign-up, sign-in and sessions |
| 2026-10-12 | **SQS** queue per job type, each with a **DLQ** after 5 failures | Separate visibility timeouts and retries; alarms on DLQ depth |
| 2026-10-12 | **EventBridge Scheduler** triggers daily reminders | Avoids duplicate sends from an in-process cron |
| 2026-10-12 | **S3 + CloudFront (OAC)** for media, presigned uploads | File bytes never pass through EC2 |
| 2026-10-12 | **Amazon Polly** for TTS, **Amazon SES** for reminder email | Managed services that fit the async worker |
| 2026-10-12 | **GitHub Actions** CI on PRs; deploys from `main` through ECR + SSM with OIDC | No long-lived AWS keys |

---
_Last updated: 2026-10-12 by `add-decks-and-cards` ([#60](https://github.com/aysllanferreira/app-flashcards/issues/60))_
