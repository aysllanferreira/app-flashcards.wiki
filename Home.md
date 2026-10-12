# app-flashcards

Start here: what the app is, where to find things and what phase the project is in.

## What it is

A flashcards app for studying languages and anything else, built as an MVP:

- **Decks and cards** that you create, edit and import (CSV or Anki `.apkg`).
- **Spaced-repetition study sessions** that schedule each card's next review from your rating.
- **Media on cards**: images and audio, plus generated **text-to-speech** pronunciation for language cards.
- **Daily review reminders** by email when cards are due.

## Current phase

| | |
|---|---|
| **Phase** | Foundation: workflow, monorepo, system design, the API foundation and the data layer are in place; MVP features are next |
| **In flight** | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36): the data layer, Postgres in Docker, Drizzle migrations and the Anki-style schema ([PR #47](https://github.com/aysllanferreira/app-flashcards/pull/47)) |
| **Up next** | MVP build, starting with auth on the API (Clerk JWT and user sync). See [Roadmap](Roadmap) |

## Quick links

| Page | What you'll find |
|---|---|
| [Roadmap](Roadmap) | Now / Next / Later |
| [Status](Status) | What shipped, what's in flight, open questions |
| [Architecture](Architecture) | The system design diagrams and how the pieces fit |
| [Development Workflow](Development-Workflow) | How work moves from issue to release |
| [Decisions](Decisions) | Why things are the way they are |
| [Changelog](Changelog) | Every shipped change, newest first |

| Repository | |
|---|---|
| Code | [https://github.com/aysllanferreira/app-flashcards](https://github.com/aysllanferreira/app-flashcards) |
| Issues | [https://github.com/aysllanferreira/app-flashcards/issues](https://github.com/aysllanferreira/app-flashcards/issues) |
| Pull requests | [https://github.com/aysllanferreira/app-flashcards/pulls](https://github.com/aysllanferreira/app-flashcards/pulls) |
| System design source | [`system-design/` on `dev`](https://github.com/aysllanferreira/app-flashcards/tree/dev/system-design) |

## Tech stack

| Layer | Choice |
|---|---|
| Monorepo | Turborepo + pnpm workspaces |
| Web | Next.js on AWS Amplify Hosting |
| API and worker | NestJS on one EC2 instance (Docker Compose, NGINX + Let's Encrypt) |
| Database | Neon Postgres (prod), Postgres in Docker via OrbStack (local) |
| Auth | Clerk |
| Async jobs | Amazon SQS with dead-letter queues, EventBridge Scheduler |
| Media and audio | S3 + CloudFront, Amazon Polly |
| Email | Amazon SES |
| DNS | Route 53 |

---
_Last updated: 2026-10-12 by `add-data-layer` ([#36](https://github.com/aysllanferreira/app-flashcards/issues/36))_
