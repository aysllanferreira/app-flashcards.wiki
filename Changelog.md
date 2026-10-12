# Changelog

One entry per shipped change, newest first. Each entry links its issue, PR and archived OpenSpec change.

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
_Last updated: 2026-10-12 by `enforce-system-design-source-of-truth` ([#9](https://github.com/aysllanferreira/app-flashcards/issues/9))_
