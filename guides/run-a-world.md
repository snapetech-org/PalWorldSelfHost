[PalWorldSelfHost](../README.md) / [Guides](README.md) / Run a world

# Run a world

- [Optional Discord control and chat relay](#optional-discord-control-and-chat-relay)
- [Mod files and structured configuration](#mod-files-and-structured-configuration)
- [Public status page](#public-status-page)
- [Backups and recovery](#backups-and-recovery)
- [Operations and upgrades](#operations-and-upgrades)

## Optional Discord control and chat relay

Use a dedicated Discord application and bot for one server deployment. Install
it into the target guild with the `bot` and `applications.commands` scopes and
only the View Channel and Send Messages permissions needed by the relay. The bot
can delete its own validation message and does not need Manage Messages. Then set
the application, guild, control-channel and user IDs in
`PALWORLD_DISCORD_*`. At least one control channel and administrator are
required; moderator IDs are optional and must not overlap administrators. The
bot registers guild-scoped slash commands at startup and uses only the Discord
Gateway `GUILDS` intent—Message Content intent and an inbound public webhook are
not required.

`/status` and `/players` return redacted operational data. Moderators may use
`/announce` and `/say`; administrators may additionally use `/save`, `/backup`
and `/restart`. Restart requires the exact argument `RESTART PALWORLD`. Every
response is ephemeral, mentions are disabled, identities are allowlisted, and
commands have persistent replay protection, rate limits, bounded output and an
audit record. The Discord application token is separate from notification
webhooks and must remain only in the root-owned environment file.

Game-to-Discord relay is disabled by default. When enabled, the same service
listens only on `127.0.0.1:PALWORLD_CHAT_RELAY_PORT` and accepts:

```http
POST /api/v1/chat
Authorization: Bearer <independent PALWORLD_CHAT_RELAY_TOKEN>
Content-Type: application/json

{"event_id":"unique-event-0001","player":"Display name","message":"hello","category":"global"}
```

The local game/mod adapter must supply a stable unique event ID and POST from the
host. Keep `PALWORLD_CHAT_RELAY_CATEGORIES=global` unless relaying guild or local
say chat is intentional. The token must contain at least 24 characters and must
not be passed in a process command line. Replays are rejected, Discord mentions
are suppressed, message length and throughput are bounded, and chat content is
not written to relay state or audit logs. `/say` provides the reverse
Discord-to-game path through the authenticated private Palworld REST announce
operation. On the opt-in `wine-windows` runtime, the shipped UE4SS hook writes
bounded events to tmpfs and a host adapter forwards them to this ingress without
giving the game process a bearer/Discord credential or persisting chat.

After changing bot settings, run:

```bash
sudo systemctl enable --now palworld-bot.service
sudo systemctl enable --now palworld-game-hook.service # wine-windows chat relay only
sudo systemctl restart palworld-bot.service
journalctl -u palworld-bot.service --since today
journalctl -u palworld-game-hook.service --since today
```

The game-hook service is useful only when `PALWORLD_RUNTIME=wine-windows`,
UE4SS is managed through the Mods panel, and the chat relay plus Discord bot are
configured. It creates the tmpfs spool before a chat event is emitted; the Lua
hook converts the Linux `/run/...` path to Wine's `Z:\\run\\...` view.

Before treating the external integration as proven, create a secret-free plan:

```bash
sudo -u palworld palworldctl discord-validation plan
```

Review its command set, effects and hash, then use that hash with
`palworldctl discord-validation execute --expected-plan-hash HASH --confirm
'VALIDATE DISCORD DELIVERY'`. Nothing contacts Discord during `plan`. Execute
authenticates the bot, verifies that its application, guild and relay channel
match the reviewed configuration, replaces the guild-scoped command set, sends
one mention-suppressed probe to `PALWORLD_DISCORD_CHAT_CHANNEL`, and deletes it
immediately. It writes `/var/lib/palworld/discord-validation.json` without the
token or any Discord identifier and audits success/failure. `status` reads that
receipt without contacting Discord and marks it stale if any bound credential,
identity, channel, role allowlist or command definition changed. Never paste the
bot token into a command or support transcript.

## Mod files and structured configuration

The administrator console manages `.pak`, `.ucas` and `.utoc` files inside the
explicit Palworld Paks root with SHA-bound uploads, preservation and reversible
quarantine. When an installed PalDefender tree contains `Config.json`, the Mods
panel additionally exposes 57 current generated/documented scalar settings grouped by anti-cheat,
protection, administration, chat, announcement, logging and runtime categories.
IP lists, ban data, filters, tokens and unknown future keys never enter the
browser response and are preserved value-for-value by the merge.

Use **Plan mod changes** first. Apply requires `APPLY MOD CONFIG`, the exact
SHA-256 of the reviewed source, the shared mutation lock, a mode-0600 private
snapshot and post-write JSON/hash verification. Rollback requires
`ROLLBACK MOD CONFIG`. No configuration action restarts the world; use a
separate reviewed restart or PalDefender `reloadcfg` after checking the plan.
The same panel discovers installed UE4SS Lua directories and changes their
bounded `mods.txt` state with `SET LUA MOD STATE`.

When private RCON is Ready, the console calls PalDefender `getrconcmds` and
shows only commands actually advertised by the running plugin. Known commands
receive argument/risk guidance; newly discovered unknown commands fail to the
critical risk class. Free-form execution still requires `EXECUTE RCON` and
retains bounded audited output.

This configuration workflow does not make Windows DLL mods executable on the
native Linux Palworld server. Use the separate supported `wine-windows` profile
and hash-pinned lifecycle described in
[`deploy/wine-modded/README.md`](../deploy/wine-modded/README.md); DLLs remain
unavailable to the default native process. The profile pins the reviewed
Palworld-specific loader and PalDefender release rather than selecting a moving
latest asset.

When private RCON discovers PalDefender, the Players panel exposes five typed
administrator actions: teleport an online player to bounded X/Y/Z, spawn one
bounded-level wild Pal at bounded X/Y/Z, grant a bounded item quantity, grant
one bounded-level Pal, or grant bounded status points. A missing command
disables only its action; failed discovery disables all five. Plans hash-bind
the target when applicable and all parameters but return only a target hash.
Execution requires `TELEPORT PLAYER`, `SPAWN PAL`, `GRANT ITEM`, `GRANT PAL`,
or `GRANT STATUS POINTS`, then uses the existing private audited RCON history.
Teleport captures position when `getpos` is advertised and fails verification
unless observed X/Y is within 250 units of the reviewed destination. Grants can
prove only command acknowledgement because the plugin has no safe read-back for
inventory, Palbox, spawned actor, or unspent status points.

These controls remain unavailable on the default native-Linux process. The
opt-in Wine profile is live-validated and exposes them only while its running
PalDefender advertises the exact command. Application-level rejection text is
treated as failure rather than acknowledgement. They do not mutate offline
saves. See
[`docs/player-actions-lab-validation.md`](../docs/player-actions-lab-validation.md).

## Public status page

Static assets are installed to `PALWORLD_PUBLIC_DIR`. A timer atomically publishes
sanitized `status.json` there every 15 seconds, so public ingress serves files only
and never proxies a request to the operations service:

```caddyfile
handle_path /palworld/* {
    root * /srv/static/palworld
    file_server
}
```

Changes under `public/` are validated by GitHub Actions. Publish them manually
from a checkout on the host that serves the public site:

```bash
PALWORLD_PUBLIC_DIR=/srv/static/palworld ./scripts/deploy-public.sh
```

The script publishes atomically and preserves the current `status.json` while
replacing versioned assets.

The map and location dataset come from
[ARXII-13/Palworld-Interactive-Map](https://github.com/ARXII-13/Palworld-Interactive-Map).
Its Apache 2.0 license is retained in `public/MAP-LICENSE.txt`; the underlying
Palworld map artwork remains Pocketpair intellectual property.

## Backups and recovery

Each maintenance run saves and stops the world, archives `Pal/Saved` and the
default settings template, creates a SHA-256 sidecar, opens the archive to
verify it, then uploads both files through rclone. Local archives are retained
for 14 days by default.

Verify an archive manually:

```bash
sudo /usr/local/lib/palworld/verify-backup.sh \
  /var/backups/palworld/palworld-YYYYMMDDTHHMMSSZ.tar.zst
```

Plan a restore first. Execution refuses online players, requires an exact phrase,
makes a protected backup, stages and validates the archive, verifies the restored
world GUID, and automatically restores the prior world tree on failure:

```bash
sudo -E palworldctl restore /var/backups/palworld/palworld-daily-....tar.zst
sudo -E palworldctl restore /var/backups/palworld/palworld-daily-....tar.zst \
  --execute --confirm 'RESTORE WORLD'
```

## Operations and upgrades

`palworldctl` covers status, players, saves, announcements, backups, graceful
restarts, update checks, settings, protected world imports, restores,
diagnostics, preflight, and audit reads.
The administrator browser adds private RCON catalog/free-form execution,
saved/scheduled commands, history, protected RCON enable/disable and staged
whitelist management. Its read-only save view includes searchable offline
profiles/Pals, pinned species work-suitability data, exact assigned-base-worker
joins, 89 bounded named POIs, a copyable planning-coordinate pin, and optional
sanitized live worker/boss/Palbox map layers. The pin never executes a player
action. Game Data is
disabled by default because not every Palworld server build implements the
official optional endpoint. Whitelist enforcement is deliberately disabled until a
non-empty intended membership list is reviewed and exactly confirmed.
The administrator file manager is constrained to config, pak-mod and log roots;
it refuses symlinks/traversal, SHA-binds bounded uploads, preserves replacements,
quarantines removals and never restarts the game automatically.
Short-lived one-use browser pairing codes can be created on the host with
`pairing.py create --role viewer --ttl 300 --confirm 'CREATE PAIRING CODE'`;
only salted hashes are persisted and the resulting session has the usual CSRF,
cookie and expiry controls.
After pulling a toolkit update, `sudo ./scripts/migrate.sh` preserves the environment
and reinstalls code and units without updating the game. To remove the toolkit while
preserving worlds, backups, state, configuration and public assets, run:

```bash
sudo ./scripts/uninstall.sh --confirm-remove-services
```

Maintainers can build a portable source release through GitHub tags or a Debian
package with `./packaging/build-deb.sh VERSION`. The package intentionally stages
the toolkit without silently creating a world; copy and edit the environment, then
run its installed `scripts/install.sh` explicitly.

Keep the operations console behind private ingress. Browser access uses expiring,
CSRF-protected admin/moderator/viewer sessions. Mutations require the independent
administrator token; moderation also requires its explicit feature gate and ban
confirmation. A separate optional integration bearer is limited to the
redacted `/api/v1/integration/*` GET routes documented by
`/api/v1/openapi.json`; it is never an operator credential. See
[`docs/operations-console.md`](../docs/operations-console.md).

[All guides](README.md) · [Back to PalWorldSelfHost](../README.md)
