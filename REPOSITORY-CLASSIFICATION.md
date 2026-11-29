---
title: "Repository Classification"
doc_type: governance
description: "The four Licorsy repository categories, what each repository owns and must not own, the single-owner matrix that prevents duplicated policy, the verified portability status of each platform repository, and the accepted gaps recorded against that model."
status: active
version: "1.33.0"
created: 2026-08-01
updated: 2026-11-29
language: en
id: repository-classification
owner: Alexandre Clemente
tags: [repositories, ownership, decoupling, platform, governance]
related: [organizational-blueprint, architecture-principles, engineering-standards, security-baseline]
---

# Repository Classification

Which repository owns what, and — just as important — what each one must not
own. This is an entry point:
[`docs/licorsy-organizational-blueprint.md`](docs/licorsy-organizational-blueprint.md)
is the canonical source, and Sections 4 and 5 there are authoritative wherever
this file summarizes.

## Categories

### Organization repositories

**`.github`** (this repository) — organization profile, default community health
files, issue and pull request templates, and shared governance documents.

**`platform-workflows`** — reusable GitHub Actions workflows: CI, security
checks, docs governance orchestration, release automation, and deployment
building blocks.

### Platform capability repositories

**`git-governance`** — branch strategy, merge permissions, commit conventions,
and governance commands for Claude Code. Does not own organization-level
defaults or project architecture.

**`docs-governance`** — deterministic documentation-consistency checks,
doc-specific CI validation, and doc review subagents. It owns its own
composite action, which callers invoke as a step; what it does not own is
generic CI orchestration — deciding *when* checks run across plugins — or
business process content.

**`interaction-governance`** — agent response format: the F1–F16 interaction
standard, the session hook that injects it, the closing-format check, and the
agent tooling catalog. Does not own document consistency or model choice.

**`model-governance`** — model routing (which model family does which job) and
the procedures that use more than one family: cross-research and
second-opinion review. Does not own response format or a phase's review
criteria — only who reviews.

### Method repository

**`ai-assisted-sdd-template`** — the golden path for new projects: the SDD
operating model, project bootstrap, and project-level governance structure.

Must **not** own organization-wide issue/PR templates, organization-wide
community health files, reusable CI implementation logic that belongs to
`platform-workflows`, or plugin logic from `git-governance`,
`docs-governance`, `interaction-governance` or `model-governance`.

### Product repositories

The organization's private product repositories, plus future internal or client
products. They implement business capabilities and consume the platform
capabilities above.

They are named here as a **class, not individually, and deliberately so.** This
repository is public and its `README.md` renders as the public organization
profile, while the product repositories are private. Naming them would publish
the organization's private project list — the same reason
`ai-assisted-sdd-template` runs a sanitization check over its public export.
Governance rules apply to the category; nothing in this file needs a specific
product's name to be actionable.

## Ownership matrix

| Concern | Single owner | Consumers |
| --- | --- | --- |
| Org profile and default community files | `.github` | all repositories |
| Reusable CI workflows | `platform-workflows` | all delivery repositories |
| Branch/merge/commit governance | `git-governance` | all repositories using Claude Code |
| Markdown/document consistency | `docs-governance` | repositories with governed docs |
| Agent response format | `interaction-governance` | all repositories using Claude Code |
| Model routing and cross-model review | `model-governance` | all repositories using AI agents |
| Project delivery method | `ai-assisted-sdd-template` | all new product repositories |
| Product-specific implementation | product repositories | project team |

## Separation rules

1. A repository may **consume** a capability without embedding its logic.
2. A repository may **reference** another repository in documentation without
   duplicating its policy.
3. Organization defaults belong in `.github`, not in every template.
4. CI workflow logic belongs in `platform-workflows`, not copied inline across
   repositories.
5. The template defines **how projects are structured**, not how every
   organization-level policy is implemented.
6. Plugins should remain portable and usable outside Licorsy.
7. A **manager-monitor** repository — one whose job is to keep the order,
   the state and the follow-up of work that lives elsewhere — **points to that
   work and does not implement it.** A step whose real work belongs to another
   repository is done there, in a session of that repository; the
   manager-monitor keeps only a line with a link and whether it finished.
   Which repository plays this role is named privately, not here.

## Portability status

Rule 6 is the blueprint's wording and is deliberately a "should" — portability
is a goal to be measured, not a gate that blocks a release. Verified state as
of 2026-08-02, unless a row gives its own date:

| Repository | Portable standalone? | Notes |
| --- | --- | --- |
| `git-governance` | Yes, with one caveat | The `pr-checks.yml` it scaffolds hardcodes `licorsy/docs-governance/action@v1`, but the step is gated so it stays inert without a local `.docgov.config.js`. A fork that also uses docs-governance would run Licorsy's action until it repoints that line |
| `docs-governance` | Yes | Engine is config-driven; all scoping comes from the consuming repository's `.docgov.config.js` |
| `ai-assisted-sdd-template` | Yes, with the CI opted out | Content is portable. The `ci-docs`/`ci-security` jobs call Licorsy's reusable workflows, but both are guarded by `if: github.repository_owner == 'licorsy'`, so a project created from the template outside this org gets no documentation or security automation until it repoints those `uses:` lines or drops the guard — an explicit choice rather than a silent dependency (gap 1, closed) |
| `interaction-governance` | Yes | Verified 2026-11-28. A Claude Code plugin with no dependency on another Licorsy repository; the Licorsy name appears only in attribution and in the hook's pointer back to its own repository |
| `model-governance` | Yes, with external CLIs | Verified 2026-11-28. No dependency on another Licorsy repository, but its procedures call other vendors' CLIs (Antigravity, Copilot) that the user must install and sign in to; `scripts/check-clis.sh` reports what is missing |
| `platform-workflows` | N/A | Organization-specific by design; it is the thing others point at |

## Known gaps

Gaps against this model and the documents that describe it. Recording them is
deliberate: an undocumented gap gets rediscovered by every future audit. Each
entry names the repository that owns the fix.

**No gap is open.** The five entries below are **accepted**: real states,
deliberately not scheduled for change, each with the condition that would
reopen it. The next gap found gets number 25.

**Closed gaps.** Items 1, 3–13, 15, 16, 18–21 and 24 are closed (2026-08-01 to
2026-08-07). Their full write-ups (finding, resolution, lessons) are in
[this file as of `9a84fa0`](https://github.com/licorsy/.github/blob/9a84fa0/REPOSITORY-CLASSIFICATION.md#known-gaps).
Other repositories cite some of them by number (for example "gap 20" in the
template's workflow comments), so numbers are never reused:

| # | Gap (closed) | Closed |
| --- | --- | --- |
| 1 | `ai-assisted-sdd-template` CI depends on Licorsy's reusable workflows (`licorsy/ai-assisted-sdd-template#19`) | 2026-08-02 |
| 3 | The scaffolded `CLAUDE.md` cites `.docgov.config.js` entries this repository's config does not define | 2026-08-01 |
| 4 | `.github/PULL_REQUEST_TEMPLATE.md` cites tooling absent here | 2026-08-01 |
| 5 | `CONTRIBUTING.md` and `GOVERNANCE.md` route document scope through `CATEGORY_DIRS` | 2026-08-01 |
| 6 | `CLAUDE.md` and the blueprint disagree on the branch prefix | 2026-08-01 |
| 7 | Repositories do not declare their plugins | 2026-08-01 |
| 8 | The scaffolded `CLAUDE.md` no longer carries stale policy, but the mechanism that let it can recur | 2026-08-02 |
| 9 | Dependency review is missing | 2026-08-02 |
| 10 | This repository's `AGENTS.md` has no counterpart in the plugin that scaffolds it | 2026-08-01 |
| 11 | Branch protection was applied to four of five repositories by something other than the plugin's script | 2026-08-01 |
| 12 | `/git-check` reports a false negative on those same four repositories | 2026-08-01 |
| 13 | `docs-governance`'s CI guard has one clause while its `CLAUDE.md` claims three | 2026-08-01 |
| 15 | `ai-assisted-sdd-template`'s commit lint still fails by construction on promotion PRs | 2026-08-01 |
| 16 | `platform-workflows` carries one of the five compliance artifacts | 2026-08-01 |
| 18 | Nothing enforces that `staging`/`main` receive only promotions | 2026-08-02 |
| 19 | The CI Conventional Commits lint cannot prevent anything | 2026-08-02 |
| 20 | Five of `ai-assisted-sdd-template`'s workflows report under one check name | 2026-08-04 |
| 21 | `setup-branch-protection.sh` silently deletes the required status checks (`licorsy/git-governance#41`) | 2026-08-04 |
| 24 | `release-integrity` cannot tell a release from a commit that still advertises unreleased work | 2026-08-07 |

**On sequencing.** Gaps 9, 18 and 19 were closed as one change per repository
rather than one promotion each. That was a correction: gap 8 had just been
closed on its own, moved `main` without a version bump, and forced a second
release cycle to turn `release-integrity` green again. The rule it taught lives
in [AGENTS.md](AGENTS.md) under "Promotion cadence": batch, promote once per
window, bump in the same breath.

### Accepted

2. **Overlap between the template's doc-consistency reviewer and
   `docs-governance`'s auditor** (owner: `ai-assisted-sdd-template`). The
   template's reviewer is a thin dispatcher into a versioned method document
   with traceability edges into the SDD graph and the phase model;
   `docs-governance`'s auditor is deliberately generic. Consolidating would
   delete method content and break those edges. **Reopen if** the two prompts
   start disagreeing about what a finding is.

14. **Two other public repositories name the private product repositories**
    (owners: `docs-governance`, `ai-assisted-sdd-template`; accepted
    2026-08-02). In `docs-governance` the names are provenance comments that
    explain why a rule's exemption exists; in the template they sit in frozen
    historical record that its metadata standard forbids rewriting. The names
    are not credentials. This repository stopped naming them on 2026-08-01.
    **Reopen if** a name ever appears in new, non-historical content.

17. **Overlap between the template's `check-adapter-sync.js` and
    `docs-governance`'s `fragment_sync`** (owner: `ai-assisted-sdd-template`).
    Since `docs-governance` v1.3.0 added `anchor`, the engine can do what the
    script does, but the script has no defect and is named in an active ADR
    (`ADR-0003`) and in frozen record; removing it means amending an accepted
    decision to delete working code. **Reopen if** the script breaks, or a
    second repository needs the same behaviour.

22. **The "Actions never runs on `develop`" invariant has two accepted
    exceptions** (owners: `docs-governance`, `ai-assisted-sdd-template`).
    `docs-governance`'s `tests.yml` runs on every pull request, because it is
    that repository's only pre-merge test signal; the template's
    `pr-checks.yml` includes `develop`, because `ci-docs` and `ci-security`
    there are a real signal, not a duplicate. `develop` has no required checks,
    so neither blocks anything. The template's duplicate `push:` triggers were
    removed (`licorsy/ai-assisted-sdd-template#24`). **Reopen if** a run on
    `develop` duplicates one the pull request already made.

23. **Squash-era commits are permanent on `staging` and `main` of
    `git-governance`, `platform-workflows` and `ai-assisted-sdd-template`**
    (measured 2026-08-03). They date from the 2026-07-31 rename and the early
    squashed promotions; the content reached every branch, and the merge-only
    ruleset stops new ones. Rewriting protected branches is not proposed. Any
    promotion-time drift check must report this signal rather than stop on it,
    as `/promote-window` does (`licorsy/git-governance#38`). **Reopen if** a
    commit unique to `staging` or `main` appears that is not from that period.

## Canonical source

[`docs/licorsy-organizational-blueprint.md`](docs/licorsy-organizational-blueprint.md),
Sections 4 and 5. Where this file and the blueprint disagree, the blueprint wins.
