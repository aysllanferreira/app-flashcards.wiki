# Architecture

How the system fits together, summarized from [`system-design/`](https://github.com/aysllanferreira/app-flashcards/tree/dev/system-design), which is the source of truth. The diagrams below are embedded straight from the `dev` branch, so they're always current.

> To change the architecture, update `system-design/` through an OpenSpec change (see [Development Workflow](Development-Workflow#system-design)). Never edit or upload diagrams here.

## Contents

1. [System context](#1-system-context)
2. [AWS architecture](#2-aws-architecture)
3. [Study session flow](#3-study-session-flow)
4. [Media upload flow](#4-media-upload-flow)
5. [Async jobs](#5-async-jobs)
6. [Data model](#6-data-model)
7. [CI/CD](#7-cicd)
8. [API structure](#8-api-structure)
9. [User sync flow](#9-user-sync-flow)
10. [Key decisions and trade-offs](#key-decisions-and-trade-offs)

## 1. System context

Learners use the Flashcards app, which depends on Clerk (auth), Neon (data) and AWS (hosting, queues, storage, TTS, email).

![System context](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/01-context.png)

## 2. AWS architecture

- **Route 53**: `app.*` points to Amplify, `api.*` to the EC2 Elastic IP, `cdn.*` to CloudFront.
- **One EC2 instance** runs Docker Compose with NGINX (Let's Encrypt TLS), the NestJS `api` and the NestJS `worker`.
- **Managed services**: SQS (+ DLQs), EventBridge Scheduler, S3, Polly, SES, SSM Parameter Store and CloudWatch.
- **Third-party SaaS**: Clerk and Neon, in the same region as AWS.

![AWS architecture](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/02-aws-architecture.png)

## 3. Study session flow

Sign in with Clerk; the API verifies the session token and creates and provisions the account on its first request ([#48](https://github.com/aysllanferreira/app-flashcards/issues/48)). Fetch the cards due now from `cards`, submit a rating, and the API inserts the review into `review_logs` and updates the card's FSRS state in one transaction. The client supplies the review id, so a retried submission is stored once.

![Study session flow](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/03-flow-study-session.png)

## 4. Media upload flow

The browser uploads straight to S3 with a presigned URL; file bytes never pass through EC2. The API records the file in `media`, stored once per user by SHA-256, and links it to a note through `note_media`. Reads go through CloudFront with Origin Access Control.

![Media upload flow](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/04-flow-media-upload.png)

## 5. Async jobs

One SQS queue per job type, each with a dead-letter queue after 5 failed receives and a CloudWatch alarm on DLQ depth.

| Job | Trigger | Queue | Visibility timeout |
|---|---|---|---|
| TTS audio | A note field with a language is saved; skipped when `tts_clips` already has the clip | `tts-jobs` | 60 s |
| Bulk import | Learner uploads CSV / `.apkg`; inserts note types, notes and cards | `import-jobs` | 15 min |
| Daily reminders | EventBridge Scheduler | `reminder-jobs` | 5 min |

![Async jobs](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/05-flow-async-jobs.png)

## 6. Data model

Postgres 18 (Docker locally, Neon in production), 13 tables modeled on Anki ([#36](https://github.com/aysllanferreira/app-flashcards/issues/36)):
- **Content:** `note_types` with their `note_type_fields` (stable keys) and `card_templates`, `notes` holding field values keyed by field key, and nested `decks` sharing `deck_presets`.
- **Study:** `cards`, one per template or cloze deletion, carrying the FSRS state; `review_logs`, the append-only history with the state before and after each review.
- **Media and TTS:** `media` (one copy per user by SHA-256), `note_media`, and the global `tts_clips` cache keyed by language, voice and text.
- **Jobs:** `import_jobs`.

Every user-owned row has `user_id`, and required references are composite foreign keys, so a row can't point at another user's data. The study queues read `cards` through partial indexes on `(deck_id, due_at)` and `(deck_id, position)`. The [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#data-model-growth-path) lists how later Anki features fit as new tables or columns.

![Data model](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/06-data-model.png)

## 7. CI/CD

Pull requests to `dev` run CI and are squash-merged; release PRs `dev -> main` use a merge commit. A release merge to `main` builds the backend image, pushes it to ECR, runs migrations and redeploys through SSM; Amplify builds the web app.

The **versioning lane** tags each app on every push: `<app>@X.Y.Z-dev.N` prereleases on `dev` (only apps turbo reports as affected), promoted to `<app>@X.Y.Z` releases on `main`. Tags are the only version state, and since tags created with `GITHUB_TOKEN` don't trigger other workflows, future deploy jobs must run in the same workflow or use `workflow_run` ([#12](https://github.com/aysllanferreira/app-flashcards/issues/12)).

![CI/CD](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/07-cicd.png)

## 8. API structure

How the NestJS API is organized inside its container ([#23](https://github.com/aysllanferreira/app-flashcards/issues/23)):
- **Entry points:** `main.ts` serves HTTP; `worker.ts` for SQS consumers is planned.
- **Request pipeline:** a global auth guard (a Clerk session token, or 401; `@Public()` routes such as `/health` and the webhook skip it; [#48](https://github.com/aysllanferreira/app-flashcards/issues/48)), then a global Zod validation pipe (400 with one message per field), then the module's controller and service, then a global serializer that shapes the response with its schema.
- **Feature modules** live in `src/modules/<name>/`. `health`, `users` (`GET /me`, account provisioning), `auth` (the guard), `webhooks` (`POST /webhooks/clerk`), `decks`, `note-types` (read-only), `notes` and `cards` serve HTTP ([#60](https://github.com/aysllanferreira/app-flashcards/issues/60)). `reviews`, `media` and `imports` hold their Drizzle tables in `schema/`, with endpoints to come.
- **Shared code:** `packages/card-templates` renders card templates, finds cloze numbers, decides which cards a note produces and sanitizes field HTML. The `notes` module uses it to generate cards, and the web app uses the same package for its live card preview, so the two can never disagree ([#64](https://github.com/aysllanferreira/app-flashcards/issues/64)).
- **Cross-cutting code** lives in `src/config` (validated env, including `WEB_ORIGIN` and the `CLERK_*` keys), `src/common` (Swagger decorators, `ErrorResponse`, `@Public()`, `@CurrentUser()`), `src/openapi` (document builder) and `src/database` (the Drizzle client, column builders and the seed; [#36](https://github.com/aysllanferreira/app-flashcards/issues/36)).
- **Migrations** are generated by `drizzle-kit` from the tables, committed in `apps/api/drizzle/` and applied with `pnpm --filter api db:migrate`.
- **The contract** is generated from the code and committed as `apps/api/openapi.json`. A drift test and Redocly lint keep it current, and Swagger UI serves it at `/docs`.

![API structure](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/08-api-structure.png)

## 9. User sync flow

How a Clerk account becomes a `users` row, and how Clerk changes reach it ([#48](https://github.com/aysllanferreira/app-flashcards/issues/48)):
- **First authenticated request:** the guard verifies the session token and runs `ensureUser`, which inserts the user (`ON CONFLICT DO NOTHING`) and, only for a new user, the "Default" deck preset and the stock note types in the same transaction. Sign-up never waits for a webhook, and concurrent first requests still provision once.
- **Clerk webhooks:** `POST /webhooks/clerk` checks the Svix signature (400, never 401). `user.created` and `user.updated` provision the account and set its primary email; `user.deleted` deletes the user and, through the cascades, everything they own. Svix retries non-2xx deliveries, and every handler is safe to replay.
- Locally, Clerk reaches the API through a tunnel (see the API README); the production endpoint comes with the AWS environment.

![User sync flow](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/09-flow-user-sync.png)

## Key decisions and trade-offs

The full table is in the [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#decisions) and summarized in [Decisions](Decisions). Accepted MVP trade-offs:

- **One EC2 instance is a single point of failure** (no ALB or Auto Scaling group).
- **Neon is outside the VPC**: database traffic crosses the internet over TLS, in the same AWS region.
- **Media is public through CloudFront**, protected only by unguessable UUID keys.
- **The shared `tts_clips` cache outlives account deletion**; a cleanup job removes clips unused for a while.
- **A deleted account can come back empty**: a still-valid session token (about 60 s) or a late `user.created` retry after `user.deleted` re-provisions it with no content. A delete marker closes the window if it ever matters.
- **Three nullable references are checked in code**, not by the database (`review_logs.card_id`, `review_logs.deck_id`, `import_jobs.deck_id`), because they must become NULL when their target is deleted.

---
_Last updated: 2026-10-12 by `add-decks-and-cards` ([#60](https://github.com/aysllanferreira/app-flashcards/issues/60))_
