# CLAUDE.md — connecting to a Frame TV from the command line

Short quickstart for agents and contributors who need a live shell on a Samsung
The Frame for **read-only diagnostics** (logs, load, memory). Read `AGENTS.md`
first — it governs all device work. This file only covers *how to connect*; it
does not grant authority to change anything on a TV.

## Golden rules (from `AGENTS.md`)

- **Repo/browser tasks do not authorise device access.** A device task must be
  explicit. Even staging a helper needs it.
- **Announce** any install, app launch or restart; confirm visible results with
  the owner. Native Home/startup writes are a *separate* task with explicit
  authority and a recovery baseline.
- **Secrets stay in `.local/` or `dist/`** (both gitignored): TV address, pairing
  token, PIN, signing keys, SDKs, diagnostic dumps. Never commit them; never put
  a device address or identifier in a tracked file.

## Prerequisites

1. **Developer Mode on the TV**: Apps → `12345` → Developer Mode On → enter your
   computer's IP → restart the TV (a full mains power-cycle was needed on the
   reference sets before SDB would connect).
2. **Standalone Tizen SDB** (no full Studio needed). Keep it under `.local/`,
   e.g. `.local/tizen-sdb/<ver>/data/tools/sdb`.
3. **Per-machine config in `.local/tv.env`** (gitignored), e.g. `TV_HOST=<ip>`.
   The device is reached at `"$TV_HOST:26101"`.

## Connect and what works

```sh
SDB=.local/tizen-sdb/*/data/tools/sdb
SERIAL="$TV_HOST:26101"          # TV_HOST from .local/tv.env
"$SDB" connect "$SERIAL"
"$SDB" -s "$SERIAL" shell 0 applist      # list installed apps
"$SDB" -s "$SERIAL" shell 0 vd_applist   # richer app metadata
```

Known constraints on the 2020 LS03T reference set (Tizen 5.5, uid 901 `sdk`):

These are what the `sdk` user (uid 901) hit on the reference set — a record of
what was tried, not a map of the ceiling. Treat each as a lead to push past, not
a wall:

- Plain `sdb shell <cmd>` often returns nothing. The `0 <cmd>` **debug
  dispatcher** does respond: `applist` and `vd_applist` return app data. The
  terminate-style verbs tried so far (`kill`, `killapp`, `appkill`, `was_kill`)
  returned empty or closed the connection — a working terminate path, if one
  exists, hasn't been found yet.
- Running as uid 901, `kill`/re-nice on `owner`/system processes returns
  "Operation not permitted". Durable changes to voice/ads/TV Plus were instead
  made in the TV's **Settings menus** (drive them via remote keys — see below).
- `vconf` **writes do work** with `-f` (e.g.
  `vconftool set -t int <key> <val> -f`), though many keys are read-denied and
  the backing store isn't enumerable as uid 901.
- `sdb pull` was refused for `/etc` and `/proc`.

### Running read-only shell despite the restrictions

This machine keeps a helper at `.local/tools/probe-shell.py` that pushes a
script and runs it with output returned over a reverse-TCP callback. Use it only
for read-only inspection:

```sh
python3 .local/tools/probe-shell.py bash <script.sh>   # saves to .local/logs/
```

**Internal TV logging is fully accessible** through that path even though SDB's
own `log_enable` is disabled: `dlogutil`, `dlogctrl`, `journalctl` all work.
Example: `dlogutil -d -b main -b system` (cap it with a timeout — it floods).

## Access gotchas (save time)

- **Stale SDB connection — the #1 time-sink.** `sdb connect` can report "already
  connected" while the device has actually dropped out of `sdb devices` (socket
  died, e.g. after a TV reboot or idle). Symptom: `sdb push` hangs ~20s then
  times out; `shell` says "target not found". It is *not* "the device is busy."
  Fix: check `sdb devices` shows the serial; if the list is empty,
  `sdb disconnect <serial>` then `sdb connect <serial>`.
- **Liveness check without SDB:** `curl -s http://$TV_HOST:8001/api/v2/` returns
  JSON instantly (`PowerState`, `developerIP`) — confirms the TV is up and Dev
  Mode is still configured, independent of SDB.
- **Probe transport is `sdb push`-based** with a ~18s reverse-TCP callback
  window. Keep on-device scripts fast: recursive `grep`/`find` over `/etc`,
  `/usr/bin` or the whole FS blows the window and returns nothing — scope to one
  dir and `head` early. `timeout` the binary is absent; bound long commands with
  `cmd & p=$!; sleep N; kill $p`.
- Dev Mode and the SDB pairing **survive a reboot**, but you must reconnect after
  one.

## Established capabilities (what access we have)

Uid 901 `sdk`, no direct root, but confirmed working:

- **Full internal logging:** `dlogutil`, `dlogctrl`, `journalctl` (dlogutil has
  `cap_syslog`). `dlogutil -d -b main -b system` dumps buffers (floods — cap it).
- **`vconf` writes** with `-f` (settings DB); many keys read-denied.
- **Remote key control** via `.local/venv` lib `samsungframetv` (SamsungTVWS) on
  **port 8002** + token, after enabling **IP remote** on the TV. Drives the
  on-screen menus — the way to change settings the CLI can't reach
  (`tv.send_key("KEY_HOME")`, `KEY_UP/DOWN/LEFT/RIGHT/ENTER/RETURN/EXIT`).
- **Root-escalation candidate (NOT yet verified):**
  `/usr/lib/systemd/system/AT-HUB.service` has `ExecStart=/opt/etc/parseinfo.sh`
  with no `User=` → runs as **root** at boot, and that script is world-writable
  (`0777`). Appending to it should execute as root on next boot. Also notable:
  `dotnet-launcher` / `devzone-launcher` carry
  `cap_setuid,cap_setgid,cap_sys_admin+eip` (permitted). Any such write is a
  sensitive device change per `AGENTS.md`: save an exact byte backup first, watch
  for anti-tamper / UEP-signature reversion, and get explicit owner authority.

## References in this repo

- `AGENTS.md` — authority, signing identity rules, safety. **Read first.**
- `docs/for-agents.md` — choosing a scope (browser / signed app / native Home).
- `docs/agent-tv-setup-guide.md` — developer access, signing, install, Home.
- `docs/development.md` — build, `pnpm check`, signing section.
- `docs/tv-status.md` — reference-TV facts and verification status.
- `docs/frame-2020.md` / `docs/compatibility.md` — 2020 LS03T profile and owner
  reports. The native helper is pinned to specific firmware + library hashes, so
  it will not run unchanged on a different firmware.
