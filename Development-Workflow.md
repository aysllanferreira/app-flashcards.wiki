# Development Workflow

How work moves from an idea to a release. The binding rules live in [`CLAUDE.md`](https://github.com/aysllanferreira/app-flashcards/blob/dev/CLAUDE.md); this page is the readable overview.

## Contents

1. [Lifecycle](#lifecycle)
2. [Issues](#issues)
3. [System design](#system-design)
4. [GitHub Wiki](#github-wiki)
5. [Branches, commits and pull requests](#branches-commits-and-pull-requests)
6. [Local development](#local-development)

## Lifecycle

Every concrete change is gated by a GitHub issue and goes through the OpenSpec phases:

| Phase | Command | What happens |
|---|---|---|
| Explore | `/opsx:explore` | Think it through. Once work is concrete, link or create an issue and check it against `system-design/`. |
| Propose | `/opsx:propose` | Scaffold a change in `openspec/changes/<name>/`: proposal (line 1 `Issue: #N`), specs, design, tasks. |
| Update | `/opsx:update` | Revise the plan; re-check issue scope and system-design alignment. |
| Apply | `/opsx:apply` | Implement the tasks, tick each issue criterion once verified, post a progress comment. The **last task** updates this wiki. |
| Archive | `/opsx:archive` | Only when every criterion is ticked, `system-design/` is current and the wiki task is done. Moves the change to `openspec/changes/archive/`. |

## Issues

GitHub issues are the single source of truth for work.

- **Format**: exactly three sections, `Motivation`, `Description` and `Acceptance Criteria`, none empty. Every criterion is a verifiable `- [ ]` checkbox.
- **Needs approval**: creating an issue, editing its text, closing it.
- **Automatic**: ticking a verified criterion, posting propose / progress / archive comments.
- **Closing**: the PR's `Closes #N` closes the issue on merge into `dev`. Archive never closes it.

## System design

[`system-design/`](https://github.com/aysllanferreira/app-flashcards/tree/dev/system-design) is the source of truth for architecture, flows, data model and CI/CD (see [Architecture](Architecture)).

- Each diagram is `NN-name.png` plus `NN-name.excalidraw`, indexed in `system-design/README.md`.
- Every proposal states `System design: no change` or lists the diagrams to add or update.
- Archive is blocked while `system-design/` doesn't reflect what shipped.

## GitHub Wiki

This wiki is updated by the **last task of every change**:

| Page | Updated |
|---|---|
| [Status](Status), [Changelog](Changelog) | Always |
| [Roadmap](Roadmap) | When scope or priorities move |
| [Architecture](Architecture) | When `system-design/` changes |
| [Decisions](Decisions) | When a decision is made or reversed |

Conventions: one purpose per page, a purpose line at the top, a `Last updated` line at the bottom, every reference linked to its issue or PR. Edit by cloning `https://github.com/aysllanferreira/app-flashcards.wiki.git` and pushing with a Conventional Commit (e.g. `docs(wiki): update status for #9`). No secrets: the wiki is public.

## Branches, commits and pull requests

| Rule | Detail |
|---|---|
| Default branch | `dev` (integration). Every PR targets it. |
| Release branch | `main`. Feature PRs never target it. |
| Merge method | Squash only; the commit title is the PR title plus `(#N)` |
| Commit messages | Conventional Commits: `type(scope): summary` (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `build`, `ci`) |
| Authorship | Repository owner only; no AI co-author trailers |
| Hooks | Husky runs commitlint on every commit and blocks local pushes to `dev` and `main` |

## Local development

| Command | What it does |
|---|---|
| `pnpm install` | Install all workspaces |
| `pnpm dev` | Web on `http://localhost:3000`, API on `http://localhost:3001` |
| `pnpm build` | Build web and API |
| `pnpm lint` | Lint both apps (report only) |
| `pnpm test` | Run tests in both apps |

---
_Last updated: 2026-10-12 by `enforce-system-design-source-of-truth` ([#9](https://github.com/aysllanferreira/app-flashcards/issues/9))_
