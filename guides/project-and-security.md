[PalWorldSelfHost](../README.md) / [Guides](README.md) / Project and security

# Project and security

- [Features](#features)
- [License](#license)
- [Local security scanning](#local-security-scanning)

## Features

- Native SteamCMD installation with automatic updates
- Loopback-only first-run browser install or exact-fingerprint adoption
- Digest-pinned Pocketpair official-image Compose deployment with persistent saves
- systemd service with restart-on-failure
- Graceful save, announcement, shutdown, update, backup, and restart workflow
- Nightly maintenance targeting 05:00 local time
- SHA-256 and archive verification before offsite upload
- Configurable rclone destination and optional LVM enforcement
- Ten-minute service, REST, listener, and backup-freshness health checks
- Role-aware private operations console with guarded controls, backup inventory,
  telemetry charts, redacted logs and event history
- Public player count, uptime, maintenance schedule, and live-coordinate map
- No public exposure of player IPs, platform identifiers, REST credentials, or
  administrative endpoints
- Shared mutation lock, persisted maintenance phases, and append-only audit log
- Player-aware update deferral with in-game warnings and a maximum wait
- Tiered verified backups, manifests, restore plans, automatic rollback, and drills
- Typed settings plans, automatically restored timed events, moderation, scheduled jobs, and activity history
- Source/SHA-pinned read-only save intelligence for offline profiles, inventory,
  Pals/Paldeck, guilds, bases and private coordinate layers
- Fail-closed private REST/RCON firewall, audited command catalog/history,
  saved/recurring commands, and a transactional enforced player allow-list
- Preservation-first configuration corruption and co-op WorldOptions recovery
- Webhook/Discord/ntfy/Gotify alerts plus optional allowlisted Matrix and
  guild-scoped Discord control bots
- Redacted diagnostics, preflight, migration, safe uninstall, CI, and releases
- Categorized presets plus guarded raw INI diff/apply/rollback with secret preservation
- English, Simplified Chinese, and Japanese private-console operation with
  browser-persisted locale selection and localized `palworldctl` command aliases

This toolkit intentionally operates exactly one Palworld world. It does not include
multi-instance orchestration or unattended Steam build downgrades. Auto-pause is
available as an explicit opt-in and remains disabled by default.

The example configuration uses a 50% XP rate, no raids, 25 Pals per base, and no
death drops. Change those values for your own community. Palworld exposes one
shared `ExpRate`; it does not provide separate stock player and Pal XP
multipliers.

## License

Project code is MIT licensed. Bundled map material has separate attribution and
licensing described above.

## Local security scanning

Run `./scripts/security-scan-local.sh` for local Semgrep CE and the Trivy scanners that fit this repository. The installed pre-commit hook runs Semgrep on staged source/config files only; Trivy runs on demand or in CI. See [security-scanning.md](../docs/security-scanning.md). Use `./scripts/update-security-tools.sh` to refresh local scanner data and the Trivy database.

[All guides](README.md) · [Back to PalWorldSelfHost](../README.md)
