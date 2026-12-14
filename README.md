# SSD Write Guard

A local-first dashboard for SSD wear and AI tool write volume on macOS. It reads disk capacity, Apple SSD SMART data, system load, and the short-term growth of agent logs and SQLite WALs. Nothing leaves the machine: no file contents, chat logs, prompts, usernames, or hostnames.

There is also an optional cleanup step: old, unused log files can be moved to a recoverable Trash folder after an explicit choice.

## What it reports

- APFS Data volume capacity, SSD model, interface, and SMART status.
- Remaining SSD life from the NVMe `Percentage Used` field, plus spare space, host writes, temperature, media errors, unsafe shutdowns, and power-on hours.
- CPU load, core count, uptime, and macOS `memory_pressure`.
- Codex log database size, WAL, `MAX(id)`, TRACE row count, and trigger ranges.
- Growth sampling for Claude, Continue, VS Code Copilot, Ollama, and Kimi Agent logs and WALs.
- Per-tool disk use and current risk for Codex, Claude, Kimi, Ollama, Cursor, Continue, and Copilot when installed.
- Write rate, monitored volume, total WAL, and a side-by-side comparison of sources.
- A separation between blocking TRACE only and blocking all logs.
- A privacy-safe JSON report you can download or import.
- Filtering of old logs by 7 / 30 / 90 days, per tool or per file.
- Cleanup with a second confirmation, a Trash quarantine, and restore-to-original.
- A step-by-step guide and a copyable prompt for agents.
- Responsive layout for desktop and mobile.

If the device or system doesn't expose `Percentage Used`, the dashboard says the field is unavailable instead of guessing life from free space.

## Run it

Node.js 20 or newer. On macOS, keep the system `sqlite3` on your path. For the real SMART numbers:

```bash
brew install smartmontools
npm start
```

Then open [http://127.0.0.1:4173](http://127.0.0.1:4173). The server binds to `127.0.0.1` only, so the scanning endpoint isn't reachable from your LAN or the internet.

The public preview detects a local assistant on `127.0.0.1:4173` and, once connected, scans and fills in the current machine. A browser can't start `npm start` for you, so on the public site you copy and run the start command yourself; "Open local assistant" only opens the address.

Opening `public/index.html` directly works read-only over `file://` and shows device data, but has no cleanup token. Run `npm start` for scanning and cleanup.

## Safety of the cleanup step

A file is only offered when every condition holds: it sits in the built-in agent log allowlist, it is a `.log` / rotated log / `.out` file, it is older than the threshold you picked, and `lsof` shows no process using it. The server re-scans on each request; the page submits candidate IDs, never paths.

Selected files move to `~/.Trash/SSD-Write-Guard-<time>-<random>/` with a `0600` restore manifest. There is no permanent-delete endpoint, and restoring never overwrites a file that already exists at the original path.

Excluded on purpose: SQLite databases, `-wal`, `-shm`, chats, indexes, models, caches, and backups. Codex's `~/.codex/logs_*.sqlite` is not under a cleanup root.

"Monitored size" counts databases and WALs to judge write risk — not space you can delete. The cleanup column separates isolatable old logs from files still in use, too recent, or needing the database-safe path.

## Monitored sources and thresholds

- Codex `~/.codex/logs_2.sqlite`
- Claude `~/Library/Logs/Claude/main.log`
- Continue index WAL
- VS Code Copilot Chat session WAL
- Ollama chat database WAL
- Kimi Agent event and conversation databases with their WALs

Thresholds are screening only: 64 KB/s growth is worth a look, 1 MB/s is high risk, and Codex above 10 INSERT/s is high risk too. A WAL existing is not itself a problem.

## Sharing it

The safest way for someone else to use it is to run `npm start` on their own machine, so all scanning stays local. If you only host `public/`, a visitor's browser can't read or clean their disk: the page tries their local assistant, and cleanup stays disabled unless that assistant is running and allows your origin.

Without a local assistant they can still generate and import a report:

```bash
npm run scan --silent > ssd-write-guard-report.json
```

Cross-origin access from the assistant allows the built-in GitHub Pages origin. For your own host, set `SSD_GUARD_ALLOWED_ORIGINS` to a comma-separated list before starting. Don't use `*` and don't bind the assistant to a public address.

## Layout

```text
public/              browser UI, dashboard, agent prompts
src/scanner.mjs      read-only system and SQLite/WAL scanner
src/cleanup.mjs      allowlisted log scan, Trash quarantine, restore
server.mjs           local HTTP server on 127.0.0.1 only
report.mjs           privacy report on the command line
test/                Node unit tests
```

## Test

```bash
npm test
SSD_GUARD_PORT=4180 SSD_GUARD_SAMPLE_MS=5000 npm start
```

## Deployment

`public/` is published as a static preview at [aerocrafter.github.io/ssd-write-guard](https://aerocrafter.github.io/ssd-write-guard/); it never touches a visitor's files. Self-hosting templates live in [`deploy/README.md`](deploy/README.md).

## License

MIT
