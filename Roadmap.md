# Roadmap

What we're doing now, what comes next and what waits until after the MVP. Each item links to its issue; items marked _no issue yet_ get one when work starts.

## Now

| Item | Issue | State |
|---|---|---|
| **Data layer**: Postgres in Docker, Drizzle migrations and the Anki-style schema (note types, notes, FSRS cards, review history, media, imports) | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) (sub-issues [#37](https://github.com/aysllanferreira/app-flashcards/issues/37)–[#41](https://github.com/aysllanferreira/app-flashcards/issues/41)) | In review: [#47](https://github.com/aysllanferreira/app-flashcards/pull/47) |

## Next: MVP build

Ordered by dependency. Each item maps to the [Architecture](Architecture) diagrams.

| # | Item | Diagrams | Issue |
|---|---|---|---|
| 1 | **Data layer**: Postgres schema and migrations (Docker locally; Neon at deploy time) | 06 | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) (in review, see Now) |
| 2 | **Auth**: Clerk on web and API, user sync webhook | 02, 03 | Web: [#13](https://github.com/aysllanferreira/app-flashcards/issues/13) (shipped); API JWT verification and user sync: _no issue yet_ |
| 3 | **Decks and cards**: create, edit, delete, list | 06 | _no issue yet_ |
| 4 | **Study session**: due cards and FSRS reviews (scheduling state and review history already in the schema) | 03, 06 | _no issue yet_ |
| 5 | **Media on cards**: presigned S3 uploads served through CloudFront | 04 | _no issue yet_ |
| 6 | **Async jobs foundation**: SQS queues, DLQs, worker container | 05 | _no issue yet_ |
| 7 | **TTS audio**: Polly pronunciation for language cards | 05 | _no issue yet_ |
| 8 | **Bulk import**: CSV and Anki `.apkg` | 05 | _no issue yet_ |
| 9 | **Daily review reminders**: EventBridge Scheduler + SES | 05 | _no issue yet_ |
| 10 | **AWS environment and CI/CD**: Route 53, EC2 + NGINX, Amplify, S3 + CloudFront, GitHub Actions deploys | 02, 07 | _no issue yet_ |

## Later: after the MVP

| Item | Why it waits | Issue |
|---|---|---|
| Scale out the API: ALB + Auto Scaling group, TLS on ACM | One EC2 instance is enough for the MVP (accepted single point of failure) | _no issue yet_ |
| Private media through CloudFront signed URLs or cookies | MVP serves media through unguessable UUID keys | _no issue yet_ |
| CI check that diagrams and their PNGs stay in sync | Out of scope for [#9](https://github.com/aysllanferreira/app-flashcards/issues/9) | _no issue yet_ |
| Automated wiki publishing | Out of scope for [#9](https://github.com/aysllanferreira/app-flashcards/issues/9) | _no issue yet_ |

---
_Last updated: 2026-10-12 by `add-data-layer` ([#36](https://github.com/aysllanferreira/app-flashcards/issues/36))_
