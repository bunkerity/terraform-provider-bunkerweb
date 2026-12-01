# Contributing

Thanks for helping improve the BunkerWeb Terraform provider. By taking part you agree to follow the [Code of Conduct](.github/CODE_OF_CONDUCT.md). Report security problems privately, as described in the [security policy](.github/SECURITY.md), never in a public issue.

## Prerequisites

- Go, at the version in `go.mod`.
- Terraform 1.8 or newer (1.10 or newer to exercise ephemeral resources). `make generate` needs the `terraform` binary on `PATH`.
- [golangci-lint](https://golangci-lint.run/) v2.
- [pre-commit](https://pre-commit.com/).

No live BunkerWeb is needed: the acceptance tests run against an in-memory fake of the BunkerWeb API in `internal/provider/test_server_test.go`.

## Set up

```shell
git clone https://github.com/bunkerity/terraform-provider-bunkerweb.git
cd terraform-provider-bunkerweb
pre-commit install
```

The hooks run whitespace and YAML checks, `gofmt -s`, `golangci-lint run`, `terraform fmt -check` on `examples/` and gitleaks on every commit. Run them on demand with `pre-commit run --all-files`.

## Workflow

```shell
make build      # go build ./...
make fmt        # gofmt -s
make lint       # golangci-lint run
make test       # unit tests
make testacc    # acceptance tests (TF_ACC=1, against the in-memory fake API)
make generate   # regenerate docs/
make            # fmt + lint + install + generate
```

Run a single test:

```shell
TF_ACC=1 go test -v -run '^TestAccBunkerWebResource$' ./internal/provider
```

When you add behavior, extend the fake API server to match the real API's routes and response shape, and add a test that fails without your change.

## Documentation is generated

Never edit `docs/` by hand. It is produced by `terraform-plugin-docs` from the schema descriptions in `internal/provider/`, the examples in `examples/` and the templates in `templates/`. After any schema, example or template change, run `make generate` and include the resulting `docs/` changes in your pull request. CI regenerates the documentation and fails on any difference.

## Adding a resource or data source

Implement it in `internal/provider/`, register it in `provider.go`, add an example under `examples/`, extend the fake API server and add tests, then run `make generate`. `AGENTS.md` describes the layout in more detail.

## Commits and pull requests

Use [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): lowercase imperative summary`, for example `fix(client): retry login on expired token`. Common types are `feat`, `fix`, `docs`, `test`, `refactor`, `ci` and `chore`. Keep the body to a few lines of plain prose that explain why.

Open pull requests against `main`, fill in the pull request template, and make sure `make lint`, `make test` and `make generate` leave a clean tree before requesting review. Dependency updates come from Renovate; do not hand-edit action SHAs or lock files for routine bumps.
