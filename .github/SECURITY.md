# Security policy

This provider holds BunkerWeb API credentials and changes the configuration of a web application firewall, so we treat every security bug as a serious issue.

## Reporting a vulnerability

Report it privately through GitHub: open the
[Security tab](https://github.com/bunkerity/terraform-provider-bunkerweb/security/advisories/new)
of this repository and choose **Report a vulnerability**. Do not open a public issue or pull request for it.

Include the provider version, the Terraform or OpenTofu version, the BunkerWeb version, and the steps or configuration needed to reproduce the problem. Remove real tokens, passwords and addresses first.

Maintainers review reports on a best-effort basis and publish a fix and an advisory once the problem is confirmed and fixed. We give no response or fix deadlines.

## What we consider high risk

- A vulnerability in the provider code, such as credential leakage into state, plan output or logs.
- A bypass of a security feature of BunkerWeb through the provider.
- A vulnerability in a third-party dependency that the provider uses.
- A risk in the build or release supply chain.

## Supported versions

Only the latest release receives fixes.

## Bounty

To encourage responsible disclosure, we may reward you with a bounty at the sole discretion of the maintainers.
