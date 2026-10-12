# Development Workflow

How work moves from an idea to a release. The binding rules live in [`CLAUDE.md`](https://github.com/aysllanferreira/app-flashcards/blob/dev/CLAUDE.md); this page is the readable overview.

## Contents

1. [Lifecycle](#lifecycle)
2. [Issues](#issues)
3. [System design](#system-design)
4. [GitHub Wiki](#github-wiki)
5. [Branches, commits and pull requests](#branches-commits-and-pull-requests)
6. [Sub-issues and integration branches](#sub-issues-and-integration-branches)
7. [Versioning](#versioning)
8. [Local development](#local-development)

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
- **Closing**: the PR's `Closes #N` closes the issue on merge into `dev`. Archive never closes it. When a change ships across several PRs, the earlier ones (and release PRs) use `Refs #N` and only the last one uses `Closes #N`. A change split into sub-issues follows [its own closing rule](#sub-issues-and-integration-branches).

## System design

[`system-design/`](https://github.com/aysllanferreira/app-flashcards/tree/dev/system-design) is the source of truth for architecture, flows, data model and CI/CD (see [Architecture](Architecture)).

- Each diagram is `NN-name.png` plus `NN-name.excalidraw`, indexed in `system-design/README.md`.
- Diagrams are edited only in their Excalidraw+ scene (`NN-name` in the `app-flashcards` collection) through the Excalidraw+ MCP, then both repo files are exported from the scene. Never hand-edit or locally render them; a Claude Code hook blocks direct edits.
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
| Default branch | `dev` (integration). Every feature PR targets it, except sub-PRs of a change split into sub-issues. |
| Integration branch | Only for a change split into sub-issues: cut from `dev`, sub-PRs are squash-merged into it, `dev` is merged in (never rebased) when it moves, and it reaches `dev` through one squash-merged PR. See [below](#sub-issues-and-integration-branches). |
| Release branch | `main`. Only release PRs from `dev` target it. |
| Merge method | Feature PRs into `dev`: squash only, titled PR title plus `(#N)`. Release PRs `dev -> main`: merge commit only, titled by the PR title. Enforced by the branch rulesets. |
| Commit messages | Conventional Commits: `type(scope): summary` (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `build`, `ci`) |
| Authorship | Repository owner only; no AI co-author trailers |
| Hooks | Husky runs commitlint on every commit and blocks local pushes to `dev` and `main` |

## Sub-issues and integration branches

One issue with one PR into `dev` is the default. When a change is too large for one reviewable PR, the owner can choose (during explore or propose) to split it into a **parent issue** with **sub-issues**, delivered through an **integration branch**. Introduced by [#22](https://github.com/aysllanferreira/app-flashcards/issues/22).

```
dev
 |
 +-- integration branch (cut from dev, pushed before the first sub-PR)
       |
       +-- sub-branch 1 --PR--> integration branch   "Refs #S1"   owner squash-merges, apply resumes
       +-- sub-branch 2 --PR--> integration branch   "Refs #S2"   owner squash-merges, apply resumes
       +-- ...
       |
       +--PR--> dev   "Closes #P" + "Closes #S" for every sub-issue   squash merge, one version bump
```

| Piece | Rule |
|---|---|
| Issues | Parent plus one sub-issue per slice, each in the issue format and approved before creation; sub-issues are created with `gh issue create --parent <parent>`. The parent's criteria cover integration; each sub-issue's cover its slice. |
| OpenSpec change | One change, linked to the parent: `proposal.md` line 1 `Issue: #P`, line 2 `Sub-issues: #S1, #S2, ...`. |
| Tasks | One task group per sub-issue, ending with: push, PR into the integration branch with `Refs #S`, progress comment on the sub-issue, **stop until the owner confirms the merge**. A final group opens the PR into `dev` and updates this wiki. |
| Apply | Reads the parent and the current sub-issue before each group; ticks each criterion on the issue that holds it. |
| Archive | Waits until every criterion on the parent and every sub-issue is ticked; summary comment on the parent; archive and wiki land on the integration branch before the final PR merges. |

## Versioning

`api` and `web` are versioned independently. Versions live only in git tags with GitHub Releases; `apps/*/package.json` stays at `0.0.0`. See [Releases](https://github.com/aysllanferreira/app-flashcards/releases).

| Push to | What the `versioning` workflow does |
|---|---|
| `dev` | For each app `turbo ls --affected` reports, tag `<app>@X.Y.Z-dev.N` and publish a prerelease. `!`/`BREAKING CHANGE` is major (minor while 0.x), `feat` is minor, anything else is patch. |
| `main` | For each app with a dev version newer than its last release, tag `<app>@X.Y.Z` and publish a release. Nothing is recalculated. |

Never edit `package.json` versions or create, move or delete `<app>@*` tags by hand. The rules are in [`openspec/specs/app-versioning/spec.md`](https://github.com/aysllanferreira/app-flashcards/blob/dev/openspec/specs/app-versioning/spec.md); introduced by [#12](https://github.com/aysllanferreira/app-flashcards/issues/12).

## Local development

| Command | What it does |
|---|---|
| `pnpm install` | Install all workspaces |
| `pnpm dev` | Web on `http://localhost:3000`, API on `http://localhost:3001` |
| `pnpm build` | Build web and API |
| `pnpm lint` | Lint both apps (report only) |
| `pnpm test` | Run tests in both apps and the versioning tool |

---
_Last updated: 2026-10-12 by `support-sub-issue-delivery` ([#22](https://github.com/aysllanferreira/app-flashcards/issues/22))_
