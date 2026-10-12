# Status

The current state of the project: what shipped, what's in flight and what's still undecided. Dates are UTC.

## At a glance

| | |
|---|---|
| **Shipped** | 4 issues, 5 pull requests |
| **In flight** | 1 issue ([#9](https://github.com/aysllanferreira/app-flashcards/issues/9)) |
| **MVP features shipped** | 0 of 10 (see [Roadmap](Roadmap)) |

## Shipped

Newest first.

| Date | Work | Issue | PR | OpenSpec change |
|---|---|---|---|---|
| 2026-10-12 | MVP system design: 7 diagrams + README | [#8](https://github.com/aysllanferreira/app-flashcards/issues/8) | [#10](https://github.com/aysllanferreira/app-flashcards/pull/10) | none (done in explore) |
| 2026-10-11 | Turborepo monorepo with Next.js web and NestJS API | [#1](https://github.com/aysllanferreira/app-flashcards/issues/1) | [#7](https://github.com/aysllanferreira/app-flashcards/pull/7) | `setup-turborepo-monorepo` |
| 2026-10-11 | Husky hooks: commitlint and blocked pushes to `dev` and `main` | [#5](https://github.com/aysllanferreira/app-flashcards/issues/5) | [#6](https://github.com/aysllanferreira/app-flashcards/pull/6) | `setup-husky-commitlint` |
| 2026-10-11 | GitHub-issue-driven OpenSpec workflow | [#2](https://github.com/aysllanferreira/app-flashcards/issues/2) | [#3](https://github.com/aysllanferreira/app-flashcards/pull/3), [#4](https://github.com/aysllanferreira/app-flashcards/pull/4) | `enforce-issue-driven-workflow` |

## In flight

| Work | Issue | PR | State |
|---|---|---|---|
| System design as source of truth + GitHub Wiki | [#9](https://github.com/aysllanferreira/app-flashcards/issues/9) | [#11](https://github.com/aysllanferreira/app-flashcards/pull/11) | Archived to `2026-10-11-enforce-system-design-source-of-truth`; awaiting merge of PR #11 |

## Open questions

| Question | Blocks | Source |
|---|---|---|
| Spaced-repetition algorithm: SM-2 or FSRS? | Study session | [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#open-questions) |
| ORM and migration tool for NestJS | Data layer | [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#open-questions) |
| AWS region and domain name | AWS environment | [system-design README](https://github.com/aysllanferreira/app-flashcards/blob/dev/system-design/README.md#open-questions) |

---
_Last updated: 2026-10-12 by `enforce-system-design-source-of-truth` ([#9](https://github.com/aysllanferreira/app-flashcards/issues/9))_
