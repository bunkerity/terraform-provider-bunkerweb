<p align="center">
	<picture>
		<source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg" />
		<img alt="Terraform provider for BunkerWeb. The BunkerWeb mark above the title, and the output of terraform plan creating one bunkerweb_service." src=".github/readme/hero-light.svg" width="100%" />
	</picture>
</p>

<p align="center">
	<a href="https://github.com/bunkerity/terraform-provider-bunkerweb/releases"><img src="https://img.shields.io/github/v/release/bunkerity/terraform-provider-bunkerweb?label=release&color=0b5577&labelColor=0b354a" alt="Latest release" /></a>
	<a href="https://github.com/bunkerity/terraform-provider-bunkerweb/actions/workflows/test.yml"><img src="https://img.shields.io/github/actions/workflow/status/bunkerity/terraform-provider-bunkerweb/test.yml?branch=main&label=tests&labelColor=0b354a" alt="Tests workflow status" /></a>
	<a href="https://github.com/bunkerity/terraform-provider-bunkerweb/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/bunkerity/terraform-provider-bunkerweb/codeql.yml?branch=main&label=CodeQL&labelColor=0b354a" alt="CodeQL workflow status" /></a>
	<a href="https://securityscorecards.dev/viewer/?uri=github.com/bunkerity/terraform-provider-bunkerweb"><img src="https://img.shields.io/ossf-scorecard/github.com/bunkerity/terraform-provider-bunkerweb?label=openssf%20scorecard&labelColor=0b354a" alt="OpenSSF Scorecard" /></a>
	<a href="https://score.getplumber.io/github.com/bunkerity/terraform-provider-bunkerweb"><img src="https://score.getplumber.io/github.com/bunkerity/terraform-provider-bunkerweb.svg" alt="Plumber CI/CD security score" /></a>
	<img src="https://img.shields.io/github/go-mod/go-version/bunkerity/terraform-provider-bunkerweb?color=0b5577&labelColor=0b354a" alt="Go version" />
	<a href="LICENSE"><img src="https://img.shields.io/github/license/bunkerity/terraform-provider-bunkerweb?color=0b5577&labelColor=0b354a" alt="License" /></a>
</p>

<p align="center">
	<a href="#quick-start">Quick start</a> ·
	<a href="#what-it-manages">What it manages</a> ·
	<a href="https://registry.terraform.io/providers/bunkerity/bunkerweb/latest/docs">Registry docs</a> ·
	<a href="examples/">Examples</a> ·
	<a href="https://docs.bunkerweb.io/">BunkerWeb docs</a>
</p>

[BunkerWeb](https://www.bunkerweb.io/) is an open-source WAF you already configure through an API. This provider puts that API behind Terraform, so a site, a ban, a ModSecurity rule or a plugin becomes a resource you review in a pull request, plan and apply. One-shot actions, such as reloading an instance or triggering a scheduler job, run as ephemeral resources and never reach state.

Install it from the registry as `bunkerity/bunkerweb`. It needs Terraform 1.8 or later, and 1.10 or later for ephemeral resources. CI also runs the acceptance tests on OpenTofu 1.12 and later. Building from source needs the Go version in `go.mod`.

## What it manages

<table>
	<tr>
		<td valign="top" width="33%">
			<b>Services</b><br />
			A site and its WAF settings, in draft or online. Read one back, snapshot it, or flip its state from a plan.<br />
			<code>bunkerweb_service</code><br />
			<code>bunkerweb_service_snapshot</code><br />
			<code>bunkerweb_service_convert</code><br />
			<code>provider::bunkerweb::service_identifier</code>
		</td>
		<td valign="top" width="33%">
			<b>Instances</b><br />
			Register BunkerWeb instances. Ping, reload, stop or delete them during apply.<br />
			<code>bunkerweb_instance</code><br />
			<code>bunkerweb_instance_action</code>
		</td>
		<td valign="top" width="33%">
			<b>Bans</b><br />
			Ban an IP for a day or for good, globally or on one service. Sync a whole list in one batch.<br />
			<code>bunkerweb_ban</code><br />
			<code>bunkerweb_ban_bulk</code>
		</td>
	</tr>
	<tr>
		<td valign="top" width="33%">
			<b>Custom configs</b><br />
			ModSecurity rules and NGINX snippets, global or per service. Upload, update and delete in bulk.<br />
			<code>bunkerweb_config</code><br />
			<code>bunkerweb_configs</code><br />
			<code>bunkerweb_config_upload</code><br />
			<code>bunkerweb_config_upload_update</code><br />
			<code>bunkerweb_config_bulk_delete</code>
		</td>
		<td valign="top" width="33%">
			<b>Plugins and jobs</b><br />
			Upload a plugin, list the installed ones, run scheduler jobs, inspect what they cached.<br />
			<code>bunkerweb_plugin</code><br />
			<code>bunkerweb_plugins</code><br />
			<code>bunkerweb_jobs</code><br />
			<code>bunkerweb_run_jobs</code><br />
			<code>bunkerweb_cache</code>
		</td>
		<td valign="top" width="33%">
			<b>Global settings</b><br />
			Pin single keys of the global configuration, or read the full set with defaults.<br />
			<code>bunkerweb_global_config_setting</code><br />
			<code>bunkerweb_global_config</code>
		</td>
	</tr>
</table>

The [full reference](#reference) below lists the same names by kind. Each has a generated page in [`docs/`](docs/).

## Quick start

```terraform
terraform {
  required_providers {
    bunkerweb = {
      source  = "bunkerity/bunkerweb"
      version = "~> 0.0"
    }
  }
}

variable "bunkerweb_token" {
  type      = string
  sensitive = true
}

provider "bunkerweb" {
  api_endpoint = "https://bunkerweb.example.com/api"
  api_token    = var.bunkerweb_token
}

resource "bunkerweb_service" "app" {
  server_name = "app.example.com"

  variables = {
    USE_REVERSE_PROXY  = "yes"
    REVERSE_PROXY_HOST = "http://10.0.0.12:8080"
    USE_MODSECURITY    = "yes"
    USE_ANTIBOT        = "captcha"
  }
}

resource "bunkerweb_ban" "scanner" {
  ip                 = "203.0.113.7"
  reason             = "port scan"
  expiration_seconds = 86400
}
```

`terraform init && terraform plan` lists both resources; the banner shows the first. The keys under `variables` are BunkerWeb settings, listed in the [BunkerWeb documentation](https://docs.bunkerweb.io/).

## Reference

<details>
<summary><b>Provider arguments and environment variables</b></summary>

<br />

| Argument          | Environment variable       | Notes                                                                    |
| ----------------- | -------------------------- | ------------------------------------------------------------------------ |
| `api_endpoint`    | `BUNKERWEB_API_ENDPOINT`   | Base URL of the API. Defaults to `https://127.0.0.1:5000/api`.           |
| `api_token`       | `BUNKERWEB_API_TOKEN`      | Bearer token. Sensitive.                                                 |
| `api_username`    | `BUNKERWEB_API_USERNAME`   | Basic authentication, exchanged for a token. Use with `api_password`.    |
| `api_password`    | `BUNKERWEB_API_PASSWORD`   | Sensitive. Use with `api_username`.                                      |
| `skip_tls_verify` | none                       | Disables certificate validation. Development only.                       |

Give either `api_token` or both `api_username` and `api_password`.

</details>

<details>
<summary><b>Every resource, data source, ephemeral resource and function</b></summary>

<br />

| Kind                    | Names                                                                                                                                                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Resources**           | `bunkerweb_service`, `bunkerweb_instance`, `bunkerweb_global_config_setting`, `bunkerweb_config`, `bunkerweb_ban`, `bunkerweb_plugin`                                                                                 |
| **Data sources**        | `bunkerweb_service`, `bunkerweb_global_config`, `bunkerweb_plugins`, `bunkerweb_cache`, `bunkerweb_jobs`, `bunkerweb_configs`                                                                                        |
| **Ephemeral resources** | `bunkerweb_service_snapshot`, `bunkerweb_service_convert`, `bunkerweb_instance_action`, `bunkerweb_run_jobs`, `bunkerweb_config_upload`, `bunkerweb_config_upload_update`, `bunkerweb_config_bulk_delete`, `bunkerweb_ban_bulk` |
| **Functions**           | `provider::bunkerweb::service_identifier`                                                                                                                                                                            |

</details>

<details>
<summary><b>Build and test locally</b></summary>

<br />

```shell
make build     # go build -v ./...
make install   # go install -v ./... into $GOBIN
make test      # unit tests
make testacc   # acceptance tests (TF_ACC=1) against the in-memory API in internal/provider/test_server_test.go
make lint      # golangci-lint
make generate  # regenerate docs/ with terraform-plugin-docs
```

Plain `make` runs `fmt`, `lint`, `install` and `generate`. `docs/` is generated: edit `templates/` and `examples/`, then run `make generate`.

To try a local build against a live BunkerWeb API:

```shell
go build -o terraform-provider-bunkerweb
cp terraform-provider-bunkerweb ~/.terraform.d/plugins/local/bunkerity/bunkerweb/0.0.1/linux_amd64/terraform-provider-bunkerweb_v0.0.1
cd test-local
terraform init
terraform plan
```

</details>

<details>
<summary><b>Integration suite in <code>test-local/</code></b></summary>

<br />

[`test-local/comprehensive-test.tf`](test-local/comprehensive-test.tf) is one Terraform plan that exercises every resource, data source, ephemeral resource and function against a live BunkerWeb API. [`test-local/test-provider.sh`](test-local/test-provider.sh) builds the provider, installs it into the local plugin directory and runs the plan. [`test-local/TEST-README.md`](test-local/TEST-README.md) describes each test (in French).

</details>

## Contributing

Issues and pull requests are welcome. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before you open a pull request. Add unit tests, and update `examples/` and the generated docs when a schema changes.

Report vulnerabilities privately through GitHub, as [`.github/SECURITY.md`](.github/SECURITY.md) describes, never in a public issue.

Licensed under [MPL 2.0](LICENSE).
