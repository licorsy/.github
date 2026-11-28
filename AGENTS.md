---
title: "AGENTS.md"
doc_type: instruction
description: "Canonical agent instructions for this repository and the source of truth CLAUDE.md points at: the branch flow, Conventional Commits requirement, the merge-method and branch-lifecycle policy enforced server-side, the autonomous-to-develop and human-gated-to-staging/main permission model, the daily promotion-window cadence and what one confirmation authorizes, and the local and remote validation layers."
status: active
version: "1.6.0"
created: 2026-08-01
updated: 2026-11-28
language: en
id: agents-instructions
owner: Alexandre Clemente
tags: [git, branching, commits, merge-policy, agents]
related: [claude-instructions, org-governance-adoption, engineering-standards, contributing]
---

# AGENTS.md

**This file is the source of truth for agent instructions in this repository.**
`CLAUDE.md` imports it and adds nothing of its own. Tool-neutral by design: any
coding agent that reads `AGENTS.md` by convention gets the same policy Claude
Code does, with no second copy to keep in sync.

The policy below originated from the `git-governance` plugin's scaffolded
`CLAUDE.md`, before the plugin scaffolded `AGENTS.md` itself — this repository
moved the policy here and extended it ahead of the plugin catching up. That gap
has since closed (`init-governance.sh` now scaffolds `AGENTS.md` first; see gap
10 in [REPOSITORY-CLASSIFICATION.md](REPOSITORY-CLASSIFICATION.md), closed
2026-08-01). What remains different here, deliberately, is the extension: the
"Promotion cadence" section below has no equivalent in the plugin's own
scaffold, since promotion-window batching is an org-level policy layered on
top of the plugin's per-repo permission model, not something the plugin itself
defines.

## Branch flow

```text
feat/* (also fix/, refactor/, docs/, chore/, hotfix/)  ->  develop  ->  staging  ->  main
```

- Work branches are created from an up-to-date `develop`.
- `develop -> staging` and `staging -> main` are promotions, never a starting point
  for new work.
- Naming: `<prefix>/<id>-<short-description>`, prefixes `feat`, `fix`,
  `refactor`, `docs`, `chore`, `hotfix`. Full taxonomy and the permission
  matrix live in `git-governance`'s `agents/git-governance-advisor.md`.

## Commit policy

- [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): description`,
  types `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `perf`, `build`, `ci`.
  Use a `BREAKING CHANGE:` footer for breaking changes.
- Small, frequent commits over large batched ones.
- `pre-commit` must run and pass **before every commit**, not just before a
  merge — see "Local validation layer" below.

## Merge policy

- **Never push directly to a protected branch.** `staging`, `main`, and
  `develop` are each protected server-side by their own ruleset (see
  `git-governance`'s `scripts/setup-branch-protection.sh`) — direct push is
  blocked on all three, not just `staging`/`main`. What distinguishes `develop`
  isn't a lighter server-side gate, it's the permission model below.
- **Every merge goes through a pull request, including into `develop`.** The
  ruleset requires one, at `required_approving_review_count: 0` — a solo
  maintainer cannot approve their own PR, so any non-zero count would deadlock
  the branch. Zero approvals is a deliberate choice, not a missing setting.
- Merging into `develop` is autonomous: Claude Code opens the PR and merges
  it once `pre-commit` and commit-message checks pass. No pause is needed —
  what makes `develop` safe to automate is that errors there are cheap to
  revert, not a lighter review requirement.
- Opening a promotion PR into `staging` or `main` needs no confirmation —
  `/prepare-merge-staging` and `/prepare-release-main` open it directly once
  their checklist passes. **Merging one always requires explicit human
  confirmation**, given after the PR exists, never inferred — even when the
  request comes from the repo owner using their own credentials, and even in
  the same breath as a request to open it. Opening never needed the
  confirmation to begin with; `/promote-window` is the path where a single
  confirmation covers both merges of a `develop -> staging -> main` window,
  asked for **by name**: what it authorizes is one **promotion window**, not
  one merge — see "Promotion cadence" below. See the permission model in
  `git-governance`'s `agents/git-governance-advisor.md`.

### Why the `staging`/`main` gate is behavioral, not server-side

It would be better if GitHub refused a merge into `staging` or `main` performed
by an agent. It cannot: the agent acts through the owner's token, and GitHub's
ACLs have no way to tell the two apart when they share one identity. The obvious
substitute — requiring one approving review — makes it *worse*, not better,
because GitHub forbids approving your own pull request, so a solo maintainer
would be locked out of their own promotion branches entirely.

The only genuinely server-side version of this control requires giving the agent
a **separate identity** (a GitHub App installation token or a machine user),
then requiring a review on `staging`/`main` with the owner as a bypass actor.
That works, and it is the standard least-privilege answer, but it changes how
Claude Code authenticates and is not in force today.

So the gate is behavioral, and it is written down in three places on purpose:
here, in the advisor subagent, and in each promotion command. Do not "fix" it by
raising the approval count.

### Merge methods

Merge commits are the default everywhere; squash is a narrow exception and
rebase-merge is off entirely. This is enforced by ruleset, per branch, not left
to whoever clicks the button:

| Target | Allowed merge methods |
| --- | --- |
| `develop` | merge commit, squash |
| `staging`, `main` | merge commit only |

Promotions must never be squashed. Squashing `develop -> staging` rewrites the
promoted commits into a new one, so `staging` no longer shares history with
`develop` and the *next* promotion re-conflicts on changes that were already
merged. That failure mode has been hit in this workspace before; merge-only on
the promotion branches is what prevents it structurally.

Squash stays available into `develop` for work branches whose intermediate
commits carry no value. Rebase-merge is disabled at the repository level because
it offers nothing this model needs and rewrites committer metadata on the way in.

### Branch lifecycle

- `delete_branch_on_merge` is **on**: work branches are deleted from the remote
  automatically when their PR merges, so cleanup is a repository setting rather
  than a step repeated by hand on every merge.
- `develop`, `staging`, and `main` are protected against deletion by the
  `deletion` rule in their ruleset. Auto-delete cannot reach them: GitHub exempts
  protected branches from it, and the rule blocks the deletion regardless. This
  matters because `develop` *is* the head branch of a `develop -> staging` pull
  request — without that protection, promoting would delete the integration
  branch.

## Promotion cadence

Promotions are batched into **one promotion window per repository per working
day**, run when the day's work is done — not one promotion per change. A day
with nothing worth promoting promotes nothing: the target is a ceiling on
ceremony, not a quota to fill. "Working day" means any day work actually
happens on a repository, weekends included for a solo maintainer — it is not
a synonym for "weekday", and several gaps in
[REPOSITORY-CLASSIFICATION.md](REPOSITORY-CLASSIFICATION.md) were closed on a
Saturday or Sunday without that being a cadence violation.

**What batches is the promotion, not the work.** Commit atomicity is unchanged
(see "Commit policy"), and work branches keep merging into `develop` one pull
request each, as often as they land — that path is autonomous and spends no
remote checks at all (see "Remote validation layer"), so batching it would save
nothing. The window exists because the expensive part of a promotion is not
machine time; it is the human decision each one spends.

### What one confirmation authorizes

One confirmation opens a window for **one repository** and covers **both
merges**: `develop -> staging` and `staging -> main`. Opening each promotion
PR is always autonomous regardless of a window, per "Merge policy" above; what
a window changes is the *merge*. Inside an open window, the agent may merge
both promotion pull requests as soon as they're opened, each only once its
required checks are green, stopping at the first red — the window is what
lets it skip the otherwise-mandatory per-hop human confirmation before each
merge. Outside a window, PRs still open on their own, but each merge still
needs its own separate confirmation.

This changes who clicks merge, and that is stated rather than elided: before,
each merge into a promotion branch was itself a human action; now, inside a
window, the human action is opening the window. What justifies the change is
that the second hop introduces nothing the first was not approved for —
`staging -> main` promotes exactly the range the confirmation named — so a
second prompt asks the same question about the same commits. The gate is
otherwise untouched: no promotion pull request is *merged* without a
confirmation — either per-hop, or once via an open window — the approval count
stays at zero for the reason given under "Merge policy", and why this gate is
behavioral rather than server-side is unchanged (see "Why the `staging`/`main`
gate is behavioral, not server-side").

### Off-cadence: `hotfix`, and the exception cadence cannot batch

- A `hotfix/` branch is a **cadence exemption only**. It opens a window when it
  is ready instead of waiting for the end of the day. Its path is unchanged —
  `develop -> staging -> main`, with the promotion-source guard rejecting
  anything else. The guard is never what gets relaxed; see "Remote validation
  layer".
- A change that introduces a **new required status check** cannot travel in the
  same window as the ruleset update that requires it. The check must merge and
  report at least once in an earlier window, or every subsequent pull request
  blocks on *"Expected — waiting for status to be reported"*. Two windows,
  deliberately.

### Bump in the same breath

Anything promoted to `main` moves `main`, so whatever records the version moves
with it — in the promoted change, not in a follow-up:

- In the three tag-consumed repositories (`git-governance`, `docs-governance`,
  `platform-workflows`) that means cutting the tag with the promotion. `main`
  moving without one is exactly the drift `release-integrity` detects.
- **This repository is not one of them**: it carries no tags and is consumed
  from its default branch, so here the clause is the per-document `version:`
  bump that `docs-governance`'s `version-bump` rule already enforces on
  promotion pull requests.

The batching half of this rule was learned the expensive way; the case that
taught it is recorded in
[REPOSITORY-CLASSIFICATION.md](REPOSITORY-CLASSIFICATION.md) under "Known gaps".

### Stacked pull requests: evaluated 2026-08-03, not adopted

GitHub's native stacked pull requests split one change into an ordered chain of
dependent pull requests. They are not adopted here. They raise the number of
pull requests rather than lowering it, and GitHub's own documentation states
that CI runs once for each pull request in a stack — both the wrong direction
for a policy whose purpose is fewer promotion cycles. What they relieve is a
review bottleneck on a team; this organization has a solo maintainer and
`required_approving_review_count: 0`, so there is no review queue for them to
relieve. Recorded here so the question stays answered instead of being
rediscovered.

## Local validation layer (primary)

`pre-commit` is the main gate, not GitHub Actions. Install once per clone:

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

Both commands are required — the first wires up the file-content hooks
(whitespace, EOF, YAML/JSON, merge-conflict markers), the second wires up the
Conventional Commits check, which runs at a different git hook stage.

## Remote validation layer (secondary, quota-conscious)

GitHub Actions (`.github/workflows/pr-checks.yml`) only runs on:

- `pull_request` targeting `staging` or `main`
- manual `workflow_dispatch`

It deliberately does **not** run on `develop` or on plain `push`. `develop`
already gets the same checks locally via `pre-commit` on every commit, and
merges into `develop` happen automatically and often — running Actions there
too would burn quota on checks that already passed locally. `staging` and `main`
are the deliberate, infrequent promotion points, so that's where spending
Actions minutes on one more remote confirmation is worth it.

The quota argument is currently theoretical here and the restriction is kept
anyway. Licorsy's repositories are public, so Actions minutes are unmetered —
measured 2026-08-03, every run in the organization reports zero billable
milliseconds. What the restriction still buys is signal: a red check means a
promotion is in trouble, which is only true while checks do not also fire on
the branch that merges dozens of times a day. It also keeps the policy portable
to a private repository, where the quota argument becomes literal.

Four independent jobs run there: file-content hooks, documentation consistency,
the promotion-source guard, and security. They are **separate jobs on purpose**
— steps stop at the first failure, so a check bundled as a trailing step can be
silently skipped by an unrelated failure ahead of it. That happened: a
commit-message failure suppressed the documentation check entirely on a real
promotion, which looked merely "red on commit messages."

The **promotion-source guard** is what makes the branch flow enforceable rather
than conventional. Rulesets require a pull request but constrain nothing about
where it comes *from*, so a work branch could target `staging` or `main`
directly. The guard rejects any pull request into `staging` not from `develop`,
and into `main` not from `staging`. `hotfix/` is not an exception — see the
taxonomy in `agents/git-governance-advisor.md`.

There is deliberately **no remote Conventional Commits lint**. On a promotion
pull request every commit in range is already merged into `develop`, so such a
check can only report history that cannot be corrected without rewriting a
protected branch. The `commit-msg` hook gates every commit as it is written,
which is earlier, cheaper, and actually preventive.

## Companion plugins

`git-governance` owns branch taxonomy, commit format, and merge permissions
for a repo. It does **not** need to own every workflow trigger — a companion
plugin may bring its own workflow instead of using the shared job in
`pr-checks.yml`, as long as it's narrowly scoped to what it actually checks
(for example, path-filtered to `**/*.md` and its own config file). For
[docs-governance](https://github.com/licorsy/docs-governance) specifically,
that file must be named exactly `.github/workflows/docs-governance.yml` — not
just any narrowly-scoped filename — because that literal string is what
`pr-checks.yml`'s guard checks for below; a differently-named docs-governance
workflow would go unrecognized and the shared job would keep running
alongside it. A different companion plugin would need its own guard, since
this specific filename check only knows about docs-governance. What to avoid
is a companion plugin
duplicating a check `pr-checks.yml` already runs broadly: the shared
`docs-governance` job in `pr-checks.yml` is guarded by all three of
`github.event_name == 'pull_request'`, `hashFiles('.docgov.config.js') != ''`,
and `hashFiles('.github/workflows/docs-governance.yml') == ''`, so it
self-disables the moment a repo adds that file — no manual toggling needed.
The job itself always runs; the three clauses gate its one meaningful step,
because `hashFiles()` is not recognized in a job-level `if:` (see
`.github/workflows/pr-checks.yml`'s own comment on this).
Keep all three clauses when copying this workflow: dropping the first means a
manual `workflow_dispatch` run passes an empty `base-sha` — only the
`version-bump` rule reads that value, and it abstains rather than fails
without one, so the other rules (frontmatter, internal-links,
changelog-retention) still run and can still fail; a dispatch run is a
*partial* check missing version-bump coverage, not a run doing nothing;
dropping the second runs the job in repos with no docs-governance config at
all; dropping the third is what would let the same check run twice on any PR
into `staging`/`main` that touches docs.

A companion's own workflow file should also match this repo's *branch*
scope, not just its path scope: `pull_request: branches: [staging, main]` plus
`workflow_dispatch: {}`, no `push:` trigger — the same reason `pr-checks.yml`
itself stays off `develop`/`push` (see "Remote validation layer" above).
docs-governance does ship a template for this (its own README's CI section)
with a placeholder `branches: [main]` and a comment pointing at exactly this
kind of taxonomy — but it has no code-level notion of `staging`/`main`, so
filling in that placeholder correctly is still a convention this repo's owner
(or `/git-check`) applies by hand, the same way path-narrowness already is.

**Local pre-commit hooks compose the same way, with one added catch:**
`${CLAUDE_PLUGIN_ROOT}` does not exist outside a Claude Code session, so a
companion plugin's own local hook (e.g. `docgov init --hook` installs
`.git/hooks/pre-commit` directly, calling `docgov` via a fixed path — a
vendored copy under `.github/`, or an absolute path to a sibling checkout)
cannot reference it. Running `pre-commit install` overwrites that hook file
wholesale. Before installing this plugin's `.pre-commit-config.yaml` hooks
into a repo that already has such a hook, register the companion's check in
that file first, so the framework extends the existing coverage instead of
silently deleting it. For docs-governance, that is its published
`docgov-changed` hook, a remote `repo:` entry with no local path (the
commented example in this plugin's `.pre-commit-config.yaml`). Use a
`repo: local` entry only for a companion that publishes no hook.

Each self-hosted plugin marketplace must use **its own plugin name** as its
marketplace name (`git-governance@git-governance`, `docs-governance@docs-governance`,
etc.) — never share a marketplace name across separate source repos. Claude
Code registers at most one marketplace per name, so two different plugins
claiming the same name means the second `marketplace add` silently replaces
the first.

## Documentation ownership

Each governed fact — the branch-prefix taxonomy, the permission matrix, the
frontmatter exceptions register, an enforcement claim like the CI guard's clause
count — has exactly **one** authoritative file. Every other file links to it
(`"see X"`) instead of restating it in its own prose:

- Taxonomy and the permission matrix → owned by `git-governance`'s
  `agents/git-governance-advisor.md` only.
- A command's behavior → owned by that command's own file only.
- A script's contract → owned by that script's header comment only.
- The frontmatter exceptions register → owned by `.docgov.config.js`, with
  [docs/org-governance-adoption.md](docs/org-governance-adoption.md) restating
  it under a `facts` pin.

This repo uses `docs-governance` (see "Companion plugins" above) to catch
restatement drift mechanically where it can. If an audit — human, `docgov`, or
an LLM auditor — finds the same fact stated in 2+ files, the fix is to add or
extend a `facts` entry in `.docgov.config.js`, not just correct the wording in
place: correcting the wording alone leaves nothing keeping the next edit from
re-breaking it.

## Replicating this setup into another repository

1. `claude plugin marketplace add licorsy/git-governance` then
   `claude plugin install git-governance@git-governance` in the target repo.
2. Run `/git-check` — it reports what's missing and, with confirmation,
   scaffolds `AGENTS.md`, `CLAUDE.md`, `.pre-commit-config.yaml`,
   `.github/workflows/pr-checks.yml`, and `.claude/settings.json` via
   `scripts/init-governance.sh`. It never overwrites an existing file in the
   target repo.
3. If the target repo doesn't have `develop`/`staging` yet, create them before
   running the protection script below.
4. `pre-commit install && pre-commit install --hook-type commit-msg`.
5. Ask Claude Code to run
   `${CLAUDE_PLUGIN_ROOT}/scripts/setup-branch-protection.sh <owner>/<repo>`
   for you (`/git-check` already offers to, once confirmed) — don't paste
   that path into a bare terminal yourself: `scripts/` is never copied into
   the target repo (see step 2's file list), and `${CLAUDE_PLUGIN_ROOT}` only
   resolves inside a Claude Code session in the first place. This is also what
   applies the merge-method and branch-lifecycle settings above.
6. Review the scaffolded pre-commit hooks — they're stack-agnostic by design;
   add language-specific linters by hand per repo.

See <https://github.com/licorsy/git-governance#readme> for the full walkthrough,
[docs/org-governance-adoption.md](docs/org-governance-adoption.md) for the
runbook and the six compliance artifacts, and `git-governance`'s
`agents/git-governance-advisor.md` for the branch taxonomy, permission matrix,
and validation vocabulary — that one resolves anywhere the plugin is installed,
since agents are registered by Claude Code, not read off disk.
