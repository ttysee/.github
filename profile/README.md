# see-tools

Small terminal tools for sysadmins. Each one shows you a server at a glance and only reads.

| Tool | Shows | |
|---|---|---|
| [wgsee](https://github.com/see-tools/wgsee) | WireGuard peers, handshakes, traffic | Nothing changes unless you start it with `--manage` |
| [ngxsee](https://github.com/see-tools/ngxsee) | nginx sites and certificates | It only reads |

What they have in common: one binary for Linux, no history and no files written, no network lookups, no alerts. `--check` gives an exit code for cron and scripts. Releases are signed with cosign and come with an SBOM.

Go, MIT licence.
