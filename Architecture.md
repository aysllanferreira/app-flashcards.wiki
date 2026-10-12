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
9. [Key decisions and trade-offs](#key-decisions-and-trade-offs)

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

Sign in with Clerk, fetch the cards due now, submit a rating, and the API updates the spaced-repetition state in one transaction.

![Study session flow](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/03-flow-study-session.png)

## 4. Media upload flow

The browser uploads straight to S3 with a presigned URL; file bytes never pass through EC2. Reads go through CloudFront with Origin Access Control.

![Media upload flow](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/04-flow-media-upload.png)

## 5. Async jobs

One SQS queue per job type, each with a dead-letter queue after 5 failed receives and a CloudWatch alarm on DLQ depth.

| Job | Trigger | Queue | Visibility timeout |
|---|---|---|---|
| TTS audio | Language card saved | `tts-jobs` | 60 s |
| Bulk import | Learner uploads CSV / `.apkg` | `import-jobs` | 15 min |
| Daily reminders | EventBridge Scheduler | `reminder-jobs` | 5 min |

![Async jobs](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/05-flow-async-jobs.png)

## 6. Data model

Postgres tables: `users`, `decks`, `cards`, `review_states`, `review_logs`, `media` and `import_jobs`. The hot query reads `review_states` by `(user_id, due_at)`.

![Data model](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/06-data-model.png)

## 7. CI/CD

Pull requests to `dev` run CI and are squash-merged; release PRs `dev -> main` use a merge commit. A release merge to `main` builds the backend image, pushes it to ECR, runs migrations and redeploys through SSM; Amplify builds the web app.

The **versioning lane** tags each app on every push: `<app>@X.Y.Z-dev.N` prereleases on `dev` (only apps turbo reports as affected), promoted to `<app>@X.Y.Z` releases on `main`. Tags are the only version state, and since tags created with `GITHUB_TOKEN` don't trigger other workflows, future deploy jobs must run in the same workflow or use `workflow_run` ([#12](https://github.com/aysllanferreira/app-flashcards/issues/12)).

![CI/CD](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/07-cicd.png)

## 8. API structure

How the NestJS API is organized inside its container ([#23](https://github.com/aysllanferreira/app-flashcards/issues/23)):
- **Entry points:** `main.ts` serves HTTP; `worker.ts` for SQS consumers is planned.
- **Request pipeline:** a global Zod validation pipe (400 with one message per field), then the module's controller and service, then a global serializer that shapes the response with its schema.
- **Feature modules** live in `src/modules/<name>/` (`health` today; users, decks, cards, reviews, media, imports and webhooks planned).
- **Cross-cutting code** lives in `src/config` (validated env), `src/common` (Swagger decorators, `ErrorResponse`) and `src/openapi` (document builder).
- **The contract** is generated from the code and committed as `apps/api/openapi.json`. A drift test and Redocly lint keep it current, and Swagger UI serves it at `/docs`.

![API structure](https://raw.githubusercontent.com/aysllanferreira/app-flashcards/dev/system-design/08-api-structure.png)

## Key decisions and trade-offs

The full table is in the [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#decisions) and summarized in [Decisions](Decisions). Accepted MVP trade-offs:

- **One EC2 instance is a single point of failure** (no ALB or Auto Scaling group).
- **Neon is outside the VPC**: database traffic crosses the internet over TLS, in the same AWS region.
- **Media is public through CloudFront**, protected only by unguessable UUID keys.

---
_Last updated: 2026-10-12 by `add-api-foundation` ([#23](https://github.com/aysllanferreira/app-flashcards/issues/23))_
