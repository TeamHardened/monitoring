# Changelog

Changes to this baseline, newest first. Each version is a tag (`vX.Y.Z`). TeamHardened pins one of them; its own [CHANGELOG 🡽](https://codefloe.com/TeamHardened/TeamHardened/src/branch/master/CHANGELOG.md) says when it moves to a newer one and what that changes on its hosts.

## v1.0.2 (2026-12-21)

- Security: Grafana 13.3.3, which fixes CVE-2026-88965 (a privilege escalation in Grafana OSS) and CVE-2026-111006, and Prometheus 3.17.0, built with Go 1.26.10 and `golang.org/x/net` 0.62.0, which fix vulnerabilities in TLS certificate trust and HTML parsing. Both stay pinned by digest. The configuration is unchanged.

## v1.0.1 (2026-12-16)

- TeamHardened hosts now clone this repository by its URL instead of copying the files from the playbook: the `projects` entries in the README name it, each with its service's `compose_file`, and read `web-config.yml` from the deployment's own copy.

## v1.0.0 (2026-12-16)

- First version as a repository of its own, with its history from TeamHardened's `samples/monitoring/` (and `docs/monitoring/` before it, where it lived there). The files are those of TeamHardened at that date; links into TeamHardened are now absolute.
