---
title: "Security and Reliability Baseline"
doc_type: governance
description: "The organization-level security and reliability controls Licorsy repositories adopt, split by whether they apply to every repository or only to those with a deployment surface, the additional controls required for regulated or sensitive systems, and how this baseline relates to the org-wide SECURITY.md policy."
status: active
version: "1.3.1"
created: 2026-08-01
updated: 2026-11-28
language: en
id: security-baseline
owner: Alexandre Clemente
tags: [security, reliability, observability, incident-response, governance]
related: [organizational-blueprint, engineering-standards, architecture-principles, security-policy]
---

# Security and Reliability Baseline

The security and reliability controls Licorsy repositories adopt. This is an
entry point: [`docs/licorsy-organizational-blueprint.md`](docs/licorsy-organizational-blueprint.md)
is the canonical source, and Section 9 there is authoritative wherever this file
summarizes.

## How this relates to `SECURITY.md`

The two files cover different surfaces and neither overrides the other:

- **[SECURITY.md](SECURITY.md)** covers **LLM and agent operational risk** —
  prompt injection, insecure output handling, excessive agency, and the rest of
  the OWASP LLM Top 10 mapping — and is where vulnerability reporting is
  defined. Only its LLM/AI-specific section is non-overridable org-wide; its
  Scope section is a default that a repository's own `SECURITY.md` takes
  precedence over.
- **This file** is the **organization-level set of infrastructure and
  application security controls**. Its repository-level controls apply
  everywhere; its runtime-level controls apply once there is a deployment
  surface.

A documentation or tooling repository needs the org `SECURITY.md` plus this
file's repository-level controls. A repository with application code needs
three things: the org `SECURITY.md`'s non-overridable LLM section, this
baseline in full, and its **own** `SECURITY.md` describing its actual
application and deployment surface — which is the artifact the org
`SECURITY.md`'s Scope section asks for.

## Baseline controls

The blueprint lists these together as what every serious project adopts. They
split by what they need in order to apply at all:

**Repository-level — every Licorsy repository, including documentation and
tooling ones:**

- branch protection and rulesets
- dependency review
- secret scanning
- third-party actions pinned by commit SHA, kept current by Dependabot
  version updates (see [Third-party actions](#third-party-actions))

**Runtime-level — every repository with a deployment surface:**

- structured logging
- tracing correlation IDs
- OpenTelemetry instrumentation
- backup strategy
- production smoke tests
- incident severity model
- blameless RCA process

The split is a reading of scope, not a relaxation: nothing here is optional for
a repository that has the surface the control applies to.

### Applied state

Across the five `licorsy` repositories that existed on 2026-08-01 — not just
this one; `interaction-governance` and `model-governance`, created later, were
not part of that verification. Branch protection
through Dependabot were verified live against the GitHub API on 2026-08-01 and
have not been re-checked since; dependency review was corrected and
re-verified on 2026-08-07, by reading each repository's `pr-checks.yml`
directly rather than the API:

| Control | State |
| --- | --- |
| Branch protection and rulesets | **Enabled.** One ruleset per protected branch on `develop`, `staging`, `main` |
| Secret scanning | **Enabled** |
| Secret scanning push protection | **Enabled** |
| Dependabot alerts and security updates | **Enabled** |
| Secret scanning validity checks | **Not available** — GitHub Advanced Security only, and this organization is on the free plan |
| Dependency review | **Enabled, all five repositories.** Each calls `platform-workflows`' `ci-security.yml`, which implements it |
| Third-party action pinning and version updates | **Policy adopted 2026-11-28** ([Third-party actions](#third-party-actions)). Applied in this repository first; rollout to the others is tracked in [licorsy/.github#63](https://github.com/licorsy/.github/issues/63) |

Push protection is the control worth naming separately: secret scanning reports
a leaked credential *after* it is pushed, push protection refuses the push. On
public repositories both are free.

The validity-checks row is recorded because the failure is silent, not loud.
`PATCH /repos/{owner}/{repo}` accepts
`security_and_analysis.secret_scanning_validity_checks.status: "enabled"`,
returns 200, and leaves the setting `disabled`. Reading the response back is the
only way to find out — which is why the first five rows above were verified
against the API rather than assumed from a successful call.

**All repository-level controls are met, except third-party action pinning**
(adopted 2026-11-28; rollout tracked in
[licorsy/.github#63](https://github.com/licorsy/.github/issues/63)). Dependency review was the last to
close, on 2026-08-02 — the gap survived unnoticed because a baseline whose own
home repository quietly failed a control read as decoration rather than as a
signal to act on. Worth being honest about what closing it bought: none of the
five repositories carries a dependency manifest today, so the check currently
passes trivially. That made it cheap to add, not urgent, and is also why
nothing here should be read as more thoroughly tested than a presence check.

### Third-party actions

The single rule for every `uses:` reference in a Licorsy workflow. Repositories
apply it; they do not restate it.

1. **Third-party actions are pinned by full commit SHA, with the release in a
   trailing comment:**
   `uses: actions/checkout@<40-hex-sha> # v7.0.1`. A tag can be moved to other
   code after review; a SHA cannot. The comment is what makes the pin readable
   and what Dependabot rewrites on update.
2. **First-party references are exempt:** `licorsy/*@vN` (for example
   `licorsy/platform-workflows/.github/workflows/ci-security.yml@v1`,
   `licorsy/docs-governance/action@v1`). The moving major tag is the release
   contract of those repositories, and their `release-integrity` monitor checks
   that it points at the latest release. Pinning them by SHA would cut
   consumers off from the fixes that contract promises.
3. **Dependabot version updates are the update mechanism.** Each repository
   carries `.github/dependabot.yml` with the `github-actions` ecosystem,
   `target-branch: develop` (updates enter through the normal flow, never
   straight into `main`), `licorsy/*` ignored, and all updates grouped into one
   pull request. This repository's [`.github/dependabot.yml`](.github/dependabot.yml)
   is the reference copy; the `git-governance` scaffold and the project
   template are to copy it rather than write their own (rollout tracked in
   [licorsy/.github#63](https://github.com/licorsy/.github/issues/63)).
   Dependabot *alerts and security updates* (Applied state above) are a
   separate, org-level setting and stay on.
4. **Initial pinning uses an existing tool** (for example
   [`pinact`](https://github.com/suzuki-shunsuke/pinact)) or a one-off lookup
   (`gh api repos/<owner>/<action>/commits/<tag> -q .sha`), run once per
   repository. No in-house helper is built for it; after the first pass,
   Dependabot keeps SHAs and comments current.

Compliance check, from a repository root; it must print nothing:

```bash
grep -rhoE 'uses: [^ ]+@[^ ]+' .github/workflows | grep -vE '@[0-9a-f]{40}|licorsy/'
```

The same rule applies to SHA-pinned actions a repository ships as templates
for others to copy, not only to the workflows it runs itself.

## Additional controls for regulated or sensitive systems

Where the system handles regulated, personal, or otherwise sensitive data, add:

- threat model
- data classification
- least privilege IAM
- encryption at rest and in transit
- audit logging

The architecture-principles rule that internet-facing systems get explicit
threat modeling is stated in
[ARCHITECTURE-PRINCIPLES.md](ARCHITECTURE-PRINCIPLES.md) and applies
independently of whether the system is regulated.

## Where these controls are documented

The baseline is implemented in code and configuration, and described in the
operations and architecture document sets defined in
[ENGINEERING-STANDARDS.md](ENGINEERING-STANDARDS.md) — in particular
`docs/architecture/security.md`, `docs/operations/incident-management.md`,
`docs/operations/backup-recovery.md`, and `docs/operations/observability.md`.

Implementation of the shared CI security checks themselves — dependency review,
secret scanning — is owned by
[platform-workflows](https://github.com/licorsy/platform-workflows), not by this
repository. Consume those workflows; do not reimplement them per repository.

## Canonical source

[`docs/licorsy-organizational-blueprint.md`](docs/licorsy-organizational-blueprint.md),
Section 9. Where this file and the blueprint disagree, the blueprint wins.
