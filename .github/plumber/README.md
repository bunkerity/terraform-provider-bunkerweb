# Plumber

CI/CD security scanning for the GitHub Actions workflows in this repository.
[Plumber](https://getplumber.io) statically analyses `.github/workflows/` for
supply-chain and pipeline misconfigurations: unpinned or unvetted actions,
`secrets: inherit`, missing `permissions:` blocks, dangerous triggers,
template injection, cache poisoning and branch protection gaps.

It complements the CodeQL workflow (Go source code) and the OpenSSF Scorecard
workflow (repository posture); none of the three overlaps with the others.

## Files

| Path | Purpose |
|---|---|
| `.plumber.yaml` | Policy overlay on top of `plumber:default`; at the repository root so the public scan at plumber's hosted service finds it |
| `.github/plumber/README.md` | This file |
| `.github/workflows/plumber.yml` | Runs Plumber on pull requests, pushes to `main` and weekly |
| `.github/workflows/codeql.yml` | CodeQL for Go; pull requests, pushes to `main` and weekly |
| `.github/workflows/scorecards-analysis.yml` | OpenSSF Scorecard; runs on `main` pushes, weekly and on branch-protection changes, never on pull requests, so its SARIF upload and score publish need no PR gating |

## Running it locally

```bash
brew install getplumber/tap/plumber        # or: docker run ghcr.io/getplumber/plumber
GH_TOKEN=$(gh auth token) plumber analyze --config .plumber.yaml --score
plumber explain ISSUE-801                  # details for a given issue code
```

`plumber analyze` scans the local workflows and queries the GitHub API for
branch protection. That last control needs a token with `Administration: read`;
without it, protection findings are incomplete rather than wrong.

## Policy

`.plumber.yaml` extends `plumber:default` and only adds an allowlist of the
third-party actions this repository relies on and the default policy does not
already trust (`actions/*`, `github/*`, `hashicorp/*`, `goreleaser/*`,
`golangci/*`, `ossf/*` and `getplumber/*` are). Each entry names an exact
`owner/repo` rather than an owner wildcard, so trust cannot spread to other or
future repositories under those accounts. Every one of them is pinned by commit
SHA in the workflows. Do not weaken a control to improve the score.

## Gating

`plumber.yml` runs directly on `pull_request`, on `push` to `main` and weekly.
No other workflow calls it, so one event produces one run and one
`plumber-report` artifact (that name is immutable within a run: calling this
workflow from another one as well would collide). If a future workflow reuses it
through `workflow_call`, remove the direct triggers it duplicates.

It is gated at `min-score: B` with `soft-fail: false`, so scores of C, D or E
fail the run. Results land in the Code Scanning tab.

On pull requests the scan still runs and gates the PR, but `upload-sarif` and
`score-push` are off: a PR run sends nothing to Code Scanning and publishes no
score. Run-scoped workflow artifacts are still uploaded; they stay attached to
the run.

Every input is set explicitly in `plumber.yml`, including those that match the
action's own defaults, so that an auditor reads the effective configuration
from the workflow alone and never has to diff it against `action.yml` at some
past tag. `verify-attestation: true` keeps the sigstore/SLSA provenance check
on the downloaded binary; `score-push: true` publishes the score used by the
hosted badge service.

Each run also uploads a `plumber-report` artifact holding the JSON report, the
PBOM, the CycloneDX SBOM and the raw SARIF (`upload-artifacts: true`). The
SARIF is redundant with Code Scanning; the PBOM and SBOM are kept as
per-run evidence of what the pipeline consumed.
