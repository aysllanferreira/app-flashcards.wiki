# Status

The current state of the project: what shipped, what's in flight and what's still undecided. Dates are UTC.

## At a glance

| | |
|---|---|
| **Shipped** | 27 issues, 38 pull requests |
| **Current versions** | api [`api@0.1.0`](https://github.com/aysllanferreira/app-flashcards/releases/tag/api%400.1.0), web [`web@0.1.0`](https://github.com/aysllanferreira/app-flashcards/releases/tag/web%400.1.0); latest dev prereleases `api@0.2.0-dev.4`, `web@0.2.0-dev.3` |
| **In flight** | Decks and cards ([#60](https://github.com/aysllanferreira/app-flashcards/issues/60)), in review as [#73](https://github.com/aysllanferreira/app-flashcards/pull/73) |
| **MVP features shipped** | 2 of 10 (data layer, auth); Decks and cards (item 3) is in review as [#73](https://github.com/aysllanferreira/app-flashcards/pull/73) (see [Roadmap](Roadmap)) |

## Shipped

Newest first.

| Date | Work | Issue | PR | OpenSpec change |
|---|---|---|---|---|
| 2026-10-12 | Auth on the API: Clerk session tokens, first-request provisioning, Clerk webhook sync, and the web app calling `GET /me` | [#48](https://github.com/aysllanferreira/app-flashcards/issues/48) (sub-issues [#49](https://github.com/aysllanferreira/app-flashcards/issues/49)–[#53](https://github.com/aysllanferreira/app-flashcards/issues/53)) | [#59](https://github.com/aysllanferreira/app-flashcards/pull/59) (sub-PRs [#54](https://github.com/aysllanferreira/app-flashcards/pull/54)–[#58](https://github.com/aysllanferreira/app-flashcards/pull/58)) | `2026-10-12-add-api-auth` |
| 2026-10-12 | Data layer: Postgres in Docker, Drizzle migrations and the Anki-style schema (13 tables) | [#36](https://github.com/aysllanferreira/app-flashcards/issues/36) (sub-issues [#37](https://github.com/aysllanferreira/app-flashcards/issues/37)–[#41](https://github.com/aysllanferreira/app-flashcards/issues/41)) | [#47](https://github.com/aysllanferreira/app-flashcards/pull/47) (sub-PRs [#42](https://github.com/aysllanferreira/app-flashcards/pull/42)–[#46](https://github.com/aysllanferreira/app-flashcards/pull/46)) | `2026-10-12-add-data-layer` |
| 2026-10-12 | API foundation: feature modules, Zod validation, OpenAPI contract | [#23](https://github.com/aysllanferreira/app-flashcards/issues/23) (sub-issues [#24](https://github.com/aysllanferreira/app-flashcards/issues/24)–[#28](https://github.com/aysllanferreira/app-flashcards/issues/28)) | [#35](https://github.com/aysllanferreira/app-flashcards/pull/35) (sub-PRs [#30](https://github.com/aysllanferreira/app-flashcards/pull/30)–[#34](https://github.com/aysllanferreira/app-flashcards/pull/34)) | `add-api-foundation` |
| 2026-10-12 | Sub-issues delivered through an integration branch | [#22](https://github.com/aysllanferreira/app-flashcards/issues/22) | [#29](https://github.com/aysllanferreira/app-flashcards/pull/29) | `support-sub-issue-delivery` |
| 2026-10-12 | Clerk authentication in the web app | [#13](https://github.com/aysllanferreira/app-flashcards/issues/13) | [#21](https://github.com/aysllanferreira/app-flashcards/pull/21) | `add-clerk-auth-web` |
| 2026-10-12 | Diagrams edited only through the Excalidraw+ MCP | [#17](https://github.com/aysllanferreira/app-flashcards/issues/17) | [#20](https://github.com/aysllanferreira/app-flashcards/pull/20) | `require-excalidraw-mcp-for-diagrams` |
| 2026-10-12 | Per-app versioning: dev prereleases on `dev`, releases on `main`; first release api 0.1.0 and web 0.1.0 | [#12](https://github.com/aysllanferreira/app-flashcards/issues/12) | [#14](https://github.com/aysllanferreira/app-flashcards/pull/14), [#15](https://github.com/aysllanferreira/app-flashcards/pull/15), [#16](https://github.com/aysllanferreira/app-flashcards/pull/16), [#18](https://github.com/aysllanferreira/app-flashcards/pull/18), [#19](https://github.com/aysllanferreira/app-flashcards/pull/19) | `add-app-versioning` |
| 2026-10-12 | System design as source of truth + GitHub Wiki | [#9](https://github.com/aysllanferreira/app-flashcards/issues/9) | [#11](https://github.com/aysllanferreira/app-flashcards/pull/11) | `enforce-system-design-source-of-truth` |
| 2026-10-12 | MVP system design: 7 diagrams + README | [#8](https://github.com/aysllanferreira/app-flashcards/issues/8) | [#10](https://github.com/aysllanferreira/app-flashcards/pull/10) | none (done in explore) |
| 2026-10-11 | Turborepo monorepo with Next.js web and NestJS API | [#1](https://github.com/aysllanferreira/app-flashcards/issues/1) | [#7](https://github.com/aysllanferreira/app-flashcards/pull/7) | `setup-turborepo-monorepo` |
| 2026-10-11 | Husky hooks: commitlint and blocked pushes to `dev` and `main` | [#5](https://github.com/aysllanferreira/app-flashcards/issues/5) | [#6](https://github.com/aysllanferreira/app-flashcards/pull/6) | `setup-husky-commitlint` |
| 2026-10-11 | GitHub-issue-driven OpenSpec workflow | [#2](https://github.com/aysllanferreira/app-flashcards/issues/2) | [#3](https://github.com/aysllanferreira/app-flashcards/pull/3), [#4](https://github.com/aysllanferreira/app-flashcards/pull/4) | `enforce-issue-driven-workflow` |

## In flight

| Work | Issue | PR | State |
|---|---|---|---|
| Decks and cards: the deck, note-type, note and card API with card generation in a shared `card-templates` package, and the web app rebuilt on Tailwind and shadcn/ui (Paper design) with the deck list, deck page, note editor with live preview and card browser | [#60](https://github.com/aysllanferreira/app-flashcards/issues/60) (sub-issues [#61](https://github.com/aysllanferreira/app-flashcards/issues/61)–[#66](https://github.com/aysllanferreira/app-flashcards/issues/66)) | [#73](https://github.com/aysllanferreira/app-flashcards/pull/73) (sub-PRs [#67](https://github.com/aysllanferreira/app-flashcards/pull/67), [#68](https://github.com/aysllanferreira/app-flashcards/pull/68), [#69](https://github.com/aysllanferreira/app-flashcards/pull/69), [#70](https://github.com/aysllanferreira/app-flashcards/pull/70), [#71](https://github.com/aysllanferreira/app-flashcards/pull/71), [#72](https://github.com/aysllanferreira/app-flashcards/pull/72), all merged into `feat/decks-and-cards`) | In review, awaiting squash-merge into `dev`. OpenSpec change `add-decks-and-cards` (archived in this PR) |

Next up after it: **Study session** (see [Roadmap](Roadmap)). An agreed follow-up from [#65](https://github.com/aysllanferreira/app-flashcards/issues/65)'s review: the sidebar "cards due today" count (_no issue yet_).

## Open questions

| Question | Blocks | Source |
|---|---|---|
| AWS region and domain name | AWS environment | [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#open-questions) |
| Does Neon offer Postgres 18 in the chosen region? If not, drop the SQL `uuidv7()` default (the app already sets ids) | AWS environment | [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#open-questions) |

The scheduler (FSRS only) and the ORM (Drizzle) were decided by [#36](https://github.com/aysllanferreira/app-flashcards/issues/36), see [Decisions](Decisions#data-layer).

---
_Last updated: 2026-10-12 by `add-decks-and-cards` ([#60](https://github.com/aysllanferreira/app-flashcards/issues/60))_
