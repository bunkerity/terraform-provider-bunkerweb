# AGENTS.md

This file provides guidance to AI coding agents working in this repository.

## Overview

Terraform provider for [BunkerWeb](https://www.bunkerweb.io/) (open-source WAF). Manages BunkerWeb
through its HTTP API. Built on the **Terraform Plugin Framework** (`terraform-plugin-framework`),
NOT the legacy SDKv2 — use framework idioms (`types.String`, `resource.Resource`, `Schema`,
plan modifiers), never `schema.Resource`/`d.Get`.

- Go at the version in `go.mod`, Terraform >= 1.8 (>= 1.10 to exercise ephemeral resources).
- Provider address: `registry.terraform.io/bunkerity/bunkerweb`.
- All implementation lives in one package: `internal/provider/`. Entrypoint: `main.go`.

## Project profile

Per the Bunkerity OSS conventions baseline (Outline: "Bunkerity OSS repository conventions and
best practices (baseline)"), adapted to Go.

- **Languages:** Go (Terraform Plugin Framework), HCL examples, GitHub Actions YAML.
- **Supported matrix:** Terraform 1.8, 1.10, 1.12 and the latest stable release (`test.yml`; Renovate
  bumps the latest leg). OpenTofu is not exercised in CI. Provider platforms are the GoReleaser
  targets in `.goreleaser.yml` (freebsd, windows, linux, darwin).
- **Artifacts:** per-platform zip archives, a GPG-signed `SHA256SUMS` and the registry manifest,
  published by `release.yml` on a `v*` tag, with a build provenance attestation over archives and
  checksums (`gh attestation verify`).
- **Required checks** (to configure as required in the `main` ruleset, by job name): `Tests passed`
  (the aggregate job in `test.yml`: build + golangci-lint, `make generate` leaves no diff, acceptance
  tests against the fake API on every Terraform leg), `Analyze GitHub Actions workflows` (Plumber,
  grade B or better), `Analyze (go)` (CodeQL). `release.yml` calls `test.yml` and publishes the
  GoReleaser draft only after it passes. OpenSSF Scorecard runs on `main`, weekly and on branch-protection changes.
- **Hooks:** run `pre-commit install` once per checkout (`.pre-commit-config.yaml`: whitespace and
  YAML hygiene, gitleaks, `gofmt -s`, `golangci-lint run`, `terraform fmt -check` on `examples/`).
  `docs/` is excluded from the formatting hooks because `make generate` owns it. Hooks do not
  replace CI; stage new files (or use `pre-commit run --files <paths>`) before trusting a run.
- **Workflow rules:** every workflow sets top-level `permissions` to `{}` or `contents: read`, each
  job declares its own least-privilege grant and `timeout-minutes`, checkouts set
  `persist-credentials: false`, and every action is pinned to a full commit SHA with a version
  comment. `lock.yml` and `issue-comment-triage.yml` carry a "managed by automation" header from
  HashiCorp's template; the local hardening there must be re-applied if the automation overwrites them.
- **Accepted exceptions:** `.plumber.yaml` trusts `crazy-max/ghaction-import-gpg` (release GPG
  signing) and `dessant/lock-threads` (lock workflow) by exact `owner/repo`. Fuzzing, Codecov,
  rulesets and environments are out of scope here; check live GitHub settings separately.

## Commands

Targets live in `GNUmakefile`:

```shell
make              # fmt + lint + install + generate (the full local pass)
make build        # go build -v ./...
make install      # go install -v ./... -> $GOBIN
make fmt          # gofmt -s -w -e .
make lint         # golangci-lint run
make test         # unit tests: go test -v -cover -timeout=120s -parallel=10 ./...
make testacc      # TF_ACC=1 go test -v -cover -timeout 120m ./...
make generate     # regenerate docs/ (see Docs section)
```

Run a single test:

```shell
TF_ACC=1 go test -v -run '^TestAccBunkerWebResource$' ./internal/provider
```

Acceptance tests (`*_test.go`, gated by `TF_ACC=1`) run against an **in-memory fake API** in
`internal/provider/test_server_test.go` — no live BunkerWeb needed. When you add behavior, extend
that fake server to match the real API's envelope and routes.

## Local manual testing

Build, drop the binary into the local plugin dir, then run Terraform in `test-local/`:

```shell
go build -o terraform-provider-bunkerweb
cp terraform-provider-bunkerweb ~/.terraform.d/plugins/local/bunkerity/bunkerweb/0.0.1/linux_amd64/terraform-provider-bunkerweb_v0.0.1
cd test-local && terraform init && terraform plan
```

`test-local/test-provider.sh` automates this against a live BunkerWeb API.

## Architecture

Flow: provider config → one shared `*bunkerWebClient` → injected into every resource/data
source/ephemeral → typed CRUD calls against the BunkerWeb API.

- **`provider.go`** — `BunkerWebProvider` defines provider schema (`api_endpoint`, `api_token`,
  `api_username`/`api_password`, `skip_tls_verify`; each falls back to `BUNKERWEB_API_*` env vars).
  `Configure()` builds the client and hands it out via `resp.ResourceData`, `resp.DataSourceData`,
  and `resp.EphemeralResourceData`. `Resources()`/`DataSources()`/`EphemeralResources()`/`Functions()`
  register every type — a new type MUST be added to the matching list here or it won't load.

- **`client.go`** — `bunkerWebClient` wraps all HTTP. Auth: Bearer `api_token`, or Basic auth
  exchanged for a token via `Login()`. There is no `data` wrapper: `do()` reads `status`, `message` and
  FastAPI's `detail` from the body only to gate errors, then decodes the whole body into the typed
  result, so endpoint payloads sit at the top level next to `status` (e.g. `settings` on
  `GET /global_config`). Some calls return `status` only and `POST /auth` returns `{token}` with no
  `status`, so an empty status on a 2xx counts as success. A non-2xx or non-success status becomes a
  typed `*bunkerWebAPIError` (carries `StatusCode`). Each endpoint has request/response structs (e.g. `ServiceCreateRequest`,
  `bunkerWebService`). Add new API calls as methods here, returning typed structs.

- **Resources** (`resource.go` = `bunkerweb_service`, plus `instance_resource.go`,
  `config_resource.go`, `ban_resource.go`, `plugin_resource.go`, `global_config_resource.go`)
  share one shape:
  - a `...Model` struct with `tfsdk:"..."` tags,
  - `Metadata`/`Schema`/`Configure`/`Create`/`Read`/`Update`/`Delete`/`ImportState`,
  - a `populateFrom<Type>()` method mapping an API struct onto the model,
  - `Read`/etc. treat a 404 (`errors.As(err, &apiErr)` + `StatusCode == http.StatusNotFound`)
    by calling `resp.State.RemoveResource(ctx)` rather than erroring.
  - immutable fields use `RequiresReplace()`; computed-stable fields use `UseStateForUnknown()`.

- **Data sources** (`data_source.go`, `*_data_source.go`) — same shape minus mutation; `Read` only.

- **Ephemeral resources** (`ephemeral_resource.go`, `*_ephemeral_resource.go`) — implement
  `ephemeral.EphemeralResource`; used for actions/snapshots/bulk ops that must NOT persist to state.

- **`terraform_conversion.go`** — shared converters: `mapFromTerraform`/`mapToTerraform` for
  `types.Map` ↔ `map[string]string`. Nullable model fields ↔ Go pointers go through
  `optionalString`/`optionalInt`/`optionalBool` (in `instance_resource.go`). Reuse these instead
  of re-deriving null/unknown handling.

To add a resource: implement the file in `internal/provider/`, register it in `provider.go`,
add an example under `examples/resources/<name>/resource.tf`, extend `test_server_test.go` and a
`*_test.go`, then `make generate`.

## Docs are generated — do not hand-edit `docs/`

`docs/` is produced by `terraform-plugin-docs` (see `tools/tools.go`) from the code schemas,
`examples/`, and `templates/*.tmpl`. After any schema/example change run `make generate`
(`gofmt`, `terraform fmt` on examples, `tfplugindocs`, and copywrite headers all run). Edit
`templates/` and `examples/`, never `docs/` directly. CI (`.github/workflows/test.yml`) runs
lint + `make generate` + acceptance tests across a Terraform version matrix, so a stale `docs/`
or unformatted code fails CI.
