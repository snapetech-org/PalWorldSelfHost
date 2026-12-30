# PalWorldSelfHost

<p align="center">
  <a href="https://github.com/snapetech-org/PalWorldSelfHost/actions/workflows/release.yml"><img src="https://github.com/snapetech-org/PalWorldSelfHost/actions/workflows/release.yml/badge.svg" alt="Release archive status"></a>
  <a href="https://github.com/snapetech-org/PalWorldSelfHost/releases/latest"><img src="https://img.shields.io/github/v/release/snapetech-org/PalWorldSelfHost?sort=date&amp;label=version&amp;color=007ec6" alt="Latest release"></a>
  <a href="https://github.com/snapetech-org/PalWorldSelfHost/releases/latest"><img src="https://img.shields.io/badge/Linux-tar.gz-32699b?logo=linux&amp;logoColor=white" alt="Linux tar.gz"></a>
  <br>
  <a href="packaging/build-deb.sh"><img src="https://img.shields.io/badge/Debian-build-A80030?logo=debian&amp;logoColor=white" alt="Debian build"></a>
  <a href="#choose-one-deployment"><img src="https://img.shields.io/badge/server-deployment-4269a5" alt="server deployment"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-de5a32" alt="license MIT"></a>
  <a href="https://github.com/snapetech-org/PalWorldSelfHost/issues"><img src="https://img.shields.io/badge/support-issues-5865F2?logo=github&amp;logoColor=white" alt="support issues"></a>
</p>

Production-oriented Palworld dedicated-server hosting for Linux. It installs
the official SteamCMD server, manages it with systemd, performs graceful nightly
maintenance, creates verified local and rclone backups, and includes private
operations and public read-only status pages.

Support PalWorldSelfHost development and hosting through [PayPal](https://www.paypal.com/donate/?business=donations%40snape.tech) or [Ko-fi](https://ko-fi.com/snapetech).

> The game uses UDP 8211 by default. Keep the operations console, REST and RCON interfaces private.

[Install](guides/install-and-configure.md#install) · [Containers](guides/install-and-configure.md#official-container-deployment) · [Backups](guides/run-a-world.md#backups-and-recovery) · [Operations](guides/run-a-world.md#operations-and-upgrades) · [Security](#security-model) · [All guides](guides/README.md)

## Choose one deployment

| Environment | How to start |
| --- | --- |
| Linux host with systemd | Check the [requirements](guides/install-and-configure.md#requirements), then follow the [SteamCMD installer](guides/install-and-configure.md#install). |
| Container host | Use the [official image guide](guides/install-and-configure.md#official-container-deployment). Check the pinned digest and persistent save volume. |
| Existing world | Back up the world and configuration. Review [adoption and installation](guides/install-and-configure.md#install) and [rollback](guides/install-and-configure.md#steam-build-pin-and-executable-rollback) before changing any path. |

## Test the world

Connect a single player, save, stop the server gracefully and start it again. Confirm the same character and world load. Create a backup and test the restore into separate storage before enabling unattended updates.

| Task | Instructions |
| --- | --- |
| Change settings or mods | [Configuration](guides/install-and-configure.md#configuration) · [Mod files](guides/run-a-world.md#mod-files-and-structured-configuration) |
| Plan an update | [Maintenance](guides/run-a-world.md#operations-and-upgrades) · [Steam build pin](guides/install-and-configure.md#steam-build-pin-and-executable-rollback) |
| Recover a world | [Backups](guides/run-a-world.md#backups-and-recovery) · [Operator console](docs/operations-console.md) |
| Publish server information | [Read-only status](guides/run-a-world.md#public-status-page) · [Optional Discord controls](guides/run-a-world.md#optional-discord-control-and-chat-relay) |

## Support

For startup trouble, capture the build ID, deployment type and the first failing service check. Strip passwords, addresses and operator tokens. Use the security policy for sensitive reports and [releases](https://github.com/snapetech-org/PalWorldSelfHost/releases) to compare deployment files.

## Security model

- UDP 8211 is the only game port intended for router forwarding.
- The operations service binds privately; verified nftables rules accept the
  game server's wildcard REST/RCON listeners only through loopback.
- Public status JSON explicitly strips IP addresses and platform identifiers.
- Mutating console actions require a separate operator token.
- The service account receives sudo permission only for packaged exact-command
  lifecycle/recovery wrappers and the read-only REST/RCON firewall check.

See [SECURITY.md](SECURITY.md) for vulnerability reporting guidance.

The pinned Palworld hosting-toolkit and dashboard comparison, exact parity
contract, and ordered implementation queue are in
[`docs/palworld-peer-feature-parity-audit.md`](docs/palworld-peer-feature-parity-audit.md).

## Guides

<a id="configuration"></a><a id="install"></a><a id="official-container-deployment"></a><a id="requirements"></a><a id="steam-build-pin-and-executable-rollback"></a>

**[Install and configure](guides/install-and-configure.md)**

<a id="backups-and-recovery"></a><a id="mod-files-and-structured-configuration"></a><a id="operations-and-upgrades"></a><a id="optional-discord-control-and-chat-relay"></a><a id="public-status-page"></a>

**[Run a world](guides/run-a-world.md)**

<a id="features"></a><a id="license"></a><a id="local-security-scanning"></a>

**[Project and security](guides/project-and-security.md)**

[Releases](https://github.com/snapetech-org/PalWorldSelfHost/releases) · [Report a security issue](SECURITY.md) · [License](LICENSE) · [Issues](https://github.com/snapetech-org/PalWorldSelfHost/issues)
