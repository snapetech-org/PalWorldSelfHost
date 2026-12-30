[PalWorldSelfHost](../README.md) / [Guides](README.md) / Install and configure

# Install and configure

- [Requirements](#requirements)
- [Install](#install)
- [Official container deployment](#official-container-deployment)
- [Steam build pin and executable rollback](#steam-build-pin-and-executable-rollback)
- [Configuration](#configuration)

## Requirements

- A modern Linux distribution with systemd
- `steamcmd`, `rclone`, `zstd`, `nftables`, Python 3, `python3-websocket`,
  `curl`, and standard GNU utilities
- Root access for installation
- An existing rclone remote for offsite backups
- UDP 8211 forwarded to the server if it should be internet-accessible

Keep TCP 8212 (Pocketpair REST), TCP 8213 (operations console), and TCP 25575
(RCON) private. The installer creates a fail-closed nftables boundary for
Palworld's wildcard REST/RCON listeners; do not remove that service while the
world is running.

If LAN clients route the server's public `/32` directly through the Palworld
host, enable `PALWORLD_HAIRPIN_NAT_ENABLED` and set `PALWORLD_LAN_CIDR`,
`PALWORLD_NETWORK_INTERFACE`, `PALWORLD_PUBLIC_IP`, and `PALWORLD_BIND_IP`.
The installer then maintains a UDP-8211-only DNAT rule so replies retain the
public source identity expected by the client. Leave this disabled when the
router already provides working hairpin NAT.

## Install

For a browser-guided first run, clone the repository on the target host and
start the one-shot setup listener from a root terminal:

```bash
git clone https://github.com/snapetech/PalWorldSelfHost.git
cd PalWorldSelfHost
sudo ./scripts/bootstrap-server.py
```

Open the printed loopback URL on that host, or forward it without exposing the
listener: `ssh -L 8214:127.0.0.1:8214 host`. Enter the ephemeral code printed in
the root terminal. The UI can install a fresh server or fingerprint and adopt a
stopped native-Linux server tree. It checks prerequisites, builds a 15-minute
immutable plan, generates independent credentials in the browser, requires an
exact confirmation, streams bounded progress and writes a secret-free completion
receipt. It refuses non-loopback binding and any pre-existing environment file.
After success, save the credentials and stop the one-shot process with Ctrl+C.
If the one-shot process itself is interrupted after writing the environment,
resume from the root terminal with `sudo ./scripts/install.sh`; for adoption,
re-run the adoption plan and pass its fingerprint and exact confirmation again.
The installer reuses a completed adoption receipt only after its critical hashes
still match, so this recovery does not repeat or silently broaden the handoff.

For the configuration-file workflow:

```bash
sudo install -o root -g root -m 0600 \
  config/palworld-server.env.example /etc/palworld-server.env
sudo editor /etc/palworld-server.env
sudo ./scripts/install.sh
```

Generate independent, long random values for `PALWORLD_ADMIN_PASSWORD` and
`PALWORLD_OPS_TOKEN`. Configure the rclone remote before installation and never
commit the resulting environment or rclone configuration.

To attach the toolkit to an existing native-Linux Palworld tree, first stop the
unmanaged server, set `PALWORLD_INSTALL_DIR` in the environment file to that
tree, and review its adoption fingerprint:

```bash
sudo python3 scripts/adopt-existing.py plan \
  --install-dir /path/to/existing/server --state-dir /var/lib/palworld
sudo ./scripts/install.sh --adopt-existing \
  --adoption-fingerprint '<fingerprint from the reviewed plan>' \
  --confirm 'ADOPT EXISTING INSTALL'
```

Adoption verifies the Steam manifest and Linux executables, inventories worlds,
refuses symlinked or changing trees and running unmanaged server processes,
preserves the active INI as the managed raw-settings base, transfers the tree to
the locked `palworld` account, and installs management services without running
SteamCMD. An interrupted browser/installer handoff can resume the same adoption
only while the receipt fingerprint and critical executable hashes still match.
Values protected by the environment file (ports, server identity and
administrative credentials) become authoritative when the managed service starts.

The installer creates the locked-down `palworld` service account, installs the
server under `/srv/palworld/server`, and enables these units:

```text
palworld.service
palworld-maintenance.timer
palworld-health.timer
palworld-ops.service
palworld-save-intelligence.timer
palworld-auto-pause.timer
palworld-game-data.timer
palworld-public-status.timer
palworld-rcon-firewall.service
palworld-hairpin-nat.service
palworld-whitelist.timer
```

Check the deployment with:

```bash
systemctl status palworld.service
systemctl list-timers 'palworld-*'
journalctl -u palworld.service -f
palworldctl status
```

The private console selects English, Simplified Chinese, or Japanese from the
browser language and stores the operator's explicit choice locally. A direct
link can request `?lang=en`, `?lang=zh-Hans`, or `?lang=ja`. CLI commands accept
the same locales and localized aliases, for example:

```bash
palworldctl --locale zh-Hans 帮助
palworldctl --locale ja 状態
```

Machine-readable JSON keys, API routes, and exact safety confirmation phrases
remain stable English contracts in every locale.

## Official container deployment

The supported Compose path runs Pocketpair's reviewed official `amd64` image by
both tag and registry digest. It persists the complete `Saved` tree, applies a
mounted full `PalWorldSettings.ini` atomically, publishes only UDP 8211 and
performs authenticated REST save/shutdown before its process-group fallback.

```bash
cd deploy/container
cp PalWorldSettings.ini.example PalWorldSettings.ini
chmod 600 PalWorldSettings.ini
editor PalWorldSettings.ini
docker compose config --quiet
docker compose up -d
```

Do not publish REST 8212 or delete the named volume. See
[`deploy/container/README.md`](../deploy/container/README.md) and the exact-image
[`portability lab record`](../docs/portability-lab-validation.md). The Helm chart
under `deploy/helm/palworld-selfhost` has also passed exact-image Ready,
graceful-recycle and same-PVC world validation on Kubernetes 1.35.

For multiple independent worlds on one host, use the supported
[`deploy/multi-instance`](../deploy/multi-instance/README.md) manager. It creates a
separate official-image Compose project, persistent world ID, save tree,
settings and collision-checked game/query/loopback-control ports per instance;
start/stop/restart address only that project, and exact-confirmed deletion moves
the complete save tree to retirement instead of destroying it. See the
[`multi-instance runtime evidence`](../docs/multi-instance-lab-validation.md).

ARM64 Linux hosts with 4 KiB pages have a separate server-only Box64 path in
[`deploy/arm64/README.md`](../deploy/arm64/README.md). It pins qualifying peer
release `v2.6.0` by multi-arch index digest, selects its ARM64 manifest, exposes
only UDP 8211 and refuses non-ARM64 Docker daemons, non-4-KiB pages, permissive
credential files, placeholders, short admin secrets or unknown device profiles.
Run `deploy/arm64/preflight.sh` before pulling or starting it; do not apply that
Compose file over an existing native production installation.

Dedicated-server and co-op world directories can be imported offline without
altering the source. Review the plan, stop play by ensuring the roster is empty,
then execute the exact fingerprint shown by the plan:

```bash
palworldctl import-world plan /mnt/incoming/PalworldWorld
palworldctl import-world import /mnt/incoming/PalworldWorld \
  --fingerprint '<fingerprint from the reviewed plan>' --confirm 'IMPORT WORLD'
```

When more than one managed world folder exists, add
`--target-world <32-character-world-id>` to both commands. Import forces a live
save and verified protected backup, stops the service, preserves any replaced
target, selects the imported world in `GameUserSettings.ini`, and rolls the
prior world and selection back automatically if REST startup verification fails.

The private console also exposes a deliberately bounded offline save-repair
workflow. It currently supports renaming one unambiguous player, migrating one
player UID to an unused UID in the same world, replacing a disposable joined
identity, transferring progression/inventory/party/Palbox data from a read-only
sibling world into a disposable joined target identity, and cleaning duplicate
character records when player-save and guild evidence identify one canonical
instance. Bounded offline editors can update an exact player inventory slot
(including `Money` currency), player level/experience, and an owned Pal's
nickname, level, condensation rank, HP/attack/defense talents and up to four
passive IDs. It also repairs dangling character
and dynamic-item slot references and removes character/item containers or
dynamic items only when the complete Level plus every player save has no
remaining reference. Diagnose or review from the browser, or use the installed
privileged adapter directly:

```bash
sudo /usr/local/lib/palworld/ops-save-repair.sh diagnose
sudo /usr/local/lib/palworld/ops-save-repair.sh plan \
  '{"action":"rename_player","uid":"<32-hex-uid>","new_name":"New name"}'
sudo /usr/local/lib/palworld/ops-save-repair.sh apply \
  '{"action":"rename_player","uid":"<32-hex-uid>","new_name":"New name"}' \
  '<reviewed-sha256>' 'RENAME PLAYER'
```

Plan currently permits only the live-validated Steam build `24181105` and binds every world byte, the
schema signature and the immutable parser hash. Apply rechecks a zero roster,
flushes the active world, rejects any changed fingerprint, verifies a protected
backup of those exact already-flushed bytes, stops the service, mutates a private staged copy and demands decoded
structural equality after re-encoding. The staged world is atomically selected
and must pass REST startup; otherwise the original directory is restored. A
successful operation preserves the prior world below
`$PALWORLD_STATE_DIR/save-repair-preserved/`.

UID migration refuses an existing target UID and target player file. The
separate `replace_player` action supports the co-op/existing-host outcome only
after the target identity has joined: it discards that placeholder, reuses its
instance ID and refuses targets with owned data or a non-empty administered
guild. `cleanup_duplicates` refuses ambiguous canonical identity evidence and
any stale instance still referenced outside the duplicate character/guild
records. `cleanup_graph` refuses duplicate container identities, unknown slot
shapes and incomplete required sections; group-owned item containers are kept
even when ownership is implicit. `delete_inactive_players` uses the save's own
real-time clock and a 1-3650 day threshold, removes the profile, owned Pals,
empty guild and newly orphaned containers, and deletes the player file in the
same transaction. If an empty guild owns bases, it also removes the closed
ownership graph of base camps, Palbox/connected structures, workers, work
records, structure item containers, dynamic items and spawners. Retained guild
members, shared reverse references, malformed entities and unknown ownership
fail closed. `transfer_player` accepts only a 32-hex sibling world
ID, binds every byte in both worlds, requires matching validated schemas,
preserves the source unchanged and retains the joined target's UID, instance and
guild. It refuses target-owned world data, ambiguous guild membership, missing
or malformed inventory graphs and every container, dynamic-item or Pal-instance
GUID collision. When several world folders exist, the wrapper selects the live
target from `DedicatedServerName`; it never accepts an arbitrary source path.
Inventory writes require an exact player-save-bound container and slot; item-ID
replacement is refused when the slot carries dynamic metadata, while count-only
edits preserve it. All progression and Pal fields use schema-preserving bounded
property updates and exact post-encode observation.
Do not use the codec's advertised `backup` subcommands: the pinned published
binary omits their required module. See
[`docs/save-repair-lab-validation.md`](../docs/save-repair-lab-validation.md).

## Steam build pin and executable rollback

Every maintenance update snapshots the complete executable tree and Steam
appmanifest while excluding `Pal/Saved`. Snapshot metadata records the build,
manifest SHA-256 and critical launcher/server hashes. Set
`PALWORLD_STEAM_BUILD_PIN` to keep unattended maintenance on a known installed
build, or use the Builds panel/`palworldctl builds` to pin a locally retained
snapshot.

Rollback first refuses an unverified or non-local build, online players, and an
incorrect confirmation. `ROLLBACK BUILD` creates a protected save backup,
stops the world, preserves the current executable tree, restores the reviewed
snapshot without replacing `Pal/Saved`, reapplies managed settings, and requires
authenticated REST health before pinning the target. If the older executable
cannot load a newer save format, the prior executable tree is restored and its
REST health is now independently verified. An unhealthy recovery is reported as
incomplete rather than as a successful rollback; the protected save archive and
both executable snapshots remain available for operator recovery.

Pocketpair does not guarantee that newer saves can load in older game versions.
Use a protected save restore only as a separate, explicitly reviewed operation
when losing post-update progress is acceptable. See
[`docs/build-rollback-lab-validation.md`](../docs/build-rollback-lab-validation.md)
for the real two-version failure/recovery drill.

## Configuration

All deployment settings live in `/etc/palworld-server.env`. The renderer starts
from the dedicated server's currently shipped `DefaultPalWorldSettings.ini`, so
unspecified game settings remain at Pocketpair's current defaults.

Important variables:

| Variable | Purpose |
| --- | --- |
| `PALWORLD_SERVER_NAME` | Community-browser server name |
| `PALWORLD_SERVER_DESCRIPTION` | Browser description and optional status URL |
| `PALWORLD_PLAYER_EXP_RATE` | Shared global XP multiplier |
| `PALWORLD_BACKUP_LOCAL_ROOT` | Local verified archive directory |
| `PALWORLD_RCLONE_DEST` | Offsite rclone destination |
| `PALWORLD_REQUIRE_LVM_BACKUP` | Refuse backups unless the local path is on LVM |
| `PALWORLD_PUBLIC_DIR` | Directory where public static assets are installed |
| `PALWORLD_EXPECTED_HOSTNAME` | Optional deployment-host safety check |
| `PALWORLD_OPS_TOKEN` | Administrator credential for the private console and API |
| `PALWORLD_OPS_MODERATOR_TOKEN` | Optional announcement/moderation credential |
| `PALWORLD_OPS_VIEWER_TOKEN` | Optional read-only private-console credential |
| `PALWORLD_OPS_INTEGRATION_TOKEN` | Optional independent bearer token restricted to documented redacted read-only integration routes |
| `PALWORLD_ALERT_COMMAND` | Optional executable receiving a health-error string |
| `PALWORLD_AUTO_PAUSE_ENABLED` | Opt in to gracefully stopping an empty server; disabled by default |
| `PALWORLD_AUTO_PAUSE_EMPTY_MINUTES` | Continuous verified zero-player period before auto-pause (5-1440 minutes) |
| `PALWORLD_MODERATION_ENABLED` | Explicit gate for kick/ban controls |
| `PALWORLD_NOTIFY_PLAYER_EVENTS` | Route derived join/leave events through configured notifications |
| `PALWORLD_HEALTH_RECOVERY_ENABLED` | Enable bounded REST/world-stall recovery |
| `PALWORLD_STALL_FAILURE_THRESHOLD` | Consecutive failed/stalled health samples before recovery |
| `PALWORLD_MEMORY_RESTART_GIB` | Optional RSS restart threshold; `0` disables memory recovery |
| `PALWORLD_RECOVERY_*` | Cooldown, time window, and maximum automatic restart controls |
| `PALWORLD_PUBLIC_PROBE_URL` | Optional HTTPS endpoint returning `{"reachable": boolean}` for external UDP testing |
| `PALWORLD_STEAM_BUILD_PIN` | Optional immutable build ID that blocks automatic updates |
| `PALWORLD_BUILD_SNAPSHOT_ROOT` | Save-excluding local executable snapshot directory |
| `PALWORLD_BUILD_SNAPSHOT_RETENTION` | Recent executable builds retained for rollback |
| `PALWORLD_MATRIX_*` | Optional allowlisted Matrix administration bot |
| `PALWORLD_DISCORD_*` | Optional dedicated Discord application, guild/channel boundary, user-role allowlists, and relay destination |
| `PALWORLD_CHAT_RELAY_*` | Optional loopback-only, bearer-authenticated game-chat-to-Discord ingress; global chat is the default category |
| `PALWORLD_SAVE_PARSER_PATH` | Optional local parser override; the embedded source/SHA pin is still enforced |
| `PALWORLD_GAME_DATA_ENABLED` | Opt in to bounded 30-second `/game-data` actor snapshots; unsupported server builds are reported without degrading health |
| `PALWORLD_RCON_ENABLED` | Render and launch private RCON; defaults false and should be changed through the protected console workflow |
| `PALWORLD_RCON_PORT` | RCON listener protected by the required nftables boundary |

[All guides](README.md) · [Back to PalWorldSelfHost](../README.md)
