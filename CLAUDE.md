# CLAUDE.md — FlyGACA-Family

Guidance for Claude Code in the `FlyGACA/FlyGACA-Family` repository.

## Git & GitHub workflow

This section applies to every Waker (مهندس البرمجيات, مهندس العمليات, مطوّر الواجهات, دعم شرّفونا) and to every coding agent or assistant working in this repository.

### 1. Branches and worktrees

- Cut a new branch from the latest `origin/main` for every task — never commit directly to `main`.
- Name branches `<type>/<short-topic>-<YYYYMMDD>` (for example `docs/git-workflow-20261203`); one task per branch.
- Keep the primary checkout on `main` and do the work in a separate worktree or clone.
- Rebase or merge `origin/main` before opening or updating a pull request. Do not force-push a branch under review.

### 2. Pull requests

- Open every change as a **draft pull request** against `main`, with what changed, why, and how it was verified.
- Do not merge into `main`, do not enable auto-merge, and do not change repository settings (branch protection, rulesets, secrets, environments); the owner performs those actions.
- Do not deploy, publish, tag or trigger release workflows without the owner's explicit approval for that action.
- Never commit secrets or credentials.

### 3. Gates

Run these checks in order before opening or updating a pull request. They are the local commands that match this repository's actual tooling and CI.

| Gate | Command |
| --- | --- |
| Content gate | `node scripts/gate.mjs` |
| Gate tests | `node --test test/*.test.mjs` |

### 4. Review and hand-off

- The owner reviews and merges. Address review comments on the same branch; do not open a replacement pull request unless asked.
- Keep each pull request scoped to one task; split unrelated changes into separate pull requests.
- Delete the local branch and worktree after the pull request is open. The owner handles the remote branch after merge.

### 5. Ownership

- **مهندس البرمجيات (Software Engineer)** — the code author for this repository.
- **مهندس العمليات (Operations Engineer)** — owns `.github/` workflows, CI configuration and infrastructure.
- **مطوّر الواجهات (Frontend Developer)** — owns the UI layer of the flygaca websites.
- **دعم شرّفونا (Sharrafona support)** — delivers drafts only, in the Sharrafona repository, and does not write to other repositories.
