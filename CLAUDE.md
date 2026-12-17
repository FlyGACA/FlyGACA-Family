# CLAUDE.md — FlyGACA-Family

Guidance for Claude Code in the `FlyGACA/FlyGACA-Family` repository.

The shared agent rules in `AGENTS.md` are imported here, so Claude Code loads them with this file:

@AGENTS.md

## What this is

The **public directory** of the Fly GACA ecosystem: `README.md` and `REPOSITORIES.md` point readers to the right
product, repository and source of truth, with supporting pages in `content/` and brand assets in `brand/`. The
repository is public, so nothing internal, unverified or sensitive belongs here. `AGENTS.md` holds the six content
policies (disclaimer, GACAR citations, bilingual parity, repository register, links, source freshness): read it
before editing any Markdown.

## Commands

There is no `package.json`; the checks are dependency-free Node scripts.

| Task | Command |
| --- | --- |
| Content gate | `node scripts/gate.mjs` (`--strict` makes warnings fail) |
| External links | `node scripts/gate.mjs --only links --external` (needs network) |
| The gate's own tests | `node --test test/*.test.mjs` |

Do not edit the gate or its tests to make a finding disappear. Fix the content, or leave the finding for a human.

## Git & GitHub workflow (all Wakers and agents)

Enforced by branch protection on main; a brief never overrides these rules.

1. **Branching:** never commit/push to `main`, never force-push. Every task: `git fetch origin` then branch from `origin/main` (not a local branch). Name: `<type>/<topic>-<YYYYMMDD>`, type in `fix|feat|docs|ci|eval|chore`. One task = one branch = one PR. Use `git worktree`; remove worktree and local branch after the PR is opened.

2. **Pull requests:** always Draft; only Adel marks ready and merges; agents never merge/approve/dismiss. Title `"<type>: <what changed>"`. Body sections in order: **What changed**; **Verified** (exact commands + results, no unverified claims); **Not verified / residual risk**; **Reviewer requested** (مدقق الأنظمة for any GACAR/SANS/AIP/regulatory wording, مختبر الجودة for UI/flow). Keep PRs small; split unrelated changes.

3. **Gates before PR:** `node scripts/gate.mjs` and `node --test test/*.test.mjs`. *(There is no `package.json`; the repo's dependency-free gate is the check.)*

4. **Red lines:** no secrets/tokens/keys anywhere (code, briefs, PR text, logs, memory, knowledge); never add repo secrets — report missing and stop. No production changes (deploys, Vercel/Cloudflare/HF settings, DNS, billing); if a fix is config-only, write exact steps and stop. No external communication from a repo task. Regulatory text: no new numbers without a cited GACAR/AIP source; uncertain items marked «يحتاج تحقق» and routed to مدقق الأنظمة.

5. **Ownership:** one primary writer per repo — **مهندس البرمجيات (Software Engineer)** writes the code; **مهندس العمليات (Operations Engineer)** owns `.github/`, infrastructure and deploy configuration; **مطوّر الواجهات (Frontend Developer)** owns the UI layer of the flygaca websites; **دعم شرّفونا (Sharrafona support)** delivers drafts only, in the Sharrafona repository, and does not write to other repositories. Writers/advisors/analysts deliver drafts under `docs/audits/` or `docs/drafts/` on their own branch and do not edit `src/`, `evals/` or `landing/` unless a brief explicitly assigns the file set. Reviewers comment on PRs, never push to the author's branch. Scheduled automations are report-only: no branches, commits or PRs.

6. **Reporting:** only verified facts with command, commit SHA and PR URL. If a finding contradicts an earlier report (e.g. already fixed on main), say so and name the commit. Max 3–5 agent sessions per repo at once; if the daemon/runner is saturated, wait, don't loop.
