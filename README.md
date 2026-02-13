# worklog-server

A zero-dependency Python server that auto-discovers markdown content across your
project directories and serves it as Atom feeds. Subscribe in any feed reader
(NetNewsWire, Reeder, etc.) to get updates when worklogs, knowledge-base
articles, or project docs change.

## Requirements

- Python 3.11+ (uses `tomllib` from the standard library)
- macOS for `--install`/`--uninstall` (launchd); the server itself works anywhere

## Quick start

```bash
# Clone and add to PATH
git clone https://github.com/afcondon/worklog-server.git
cp worklog-server/worklog-server ~/bin/  # or symlink it

# Scan the current directory
cd ~/projects
worklog-server --list

# Scan a specific directory tree
worklog-server --root ~/projects --list

# Start the server
worklog-server --root ~/projects
```

Open <http://localhost:8384> to see discovered feeds and subscribe.

## Auto-start (macOS)

```bash
worklog-server --install                  # install + start via launchd
worklog-server --uninstall                # stop + remove
```

`--install` writes a LaunchAgent plist that starts the server at login. It
embeds the full path to `sys.executable` in the plist so launchd always uses the
correct Python interpreter regardless of your shell's `PATH`.

The plist also passes through your configured `--root` and `--author` settings
so the launchd-managed server scans the same directories you see with `--list`.

## Configuration

An optional config file is created at `~/.config/worklog-server/config.toml` on
first run:

```toml
[server]
port = 8384
# author = "Your Name"

[discovery]
# roots = ["/path/to/projects"]

# Add extra feeds manually:
# [feeds.my-notes]
# title = "My Notes"
# path = "/some/path"
# pattern = "*.md"
```

CLI flags (`--port`, `--author`, `--root`) override config file values.

## Discovery rules

The server walks each root directory and looks for three patterns:

| Kind | Trigger | Example |
|------|---------|---------|
| **Worklog** | Directory named `worklog` containing date-named files (`2025-01-15.md`) | `project/docs/worklog/2025-01-15.md` |
| **Knowledge Base** | Subdirectories of a `kb/` directory with `.md` files | `project/docs/kb/architecture/overview.md` |
| **Project Docs** | A `docs/` directory with `.md` files (not already covered above) | `project/docs/setup.md` |

Skipped directories: `.git`, `node_modules`, `output`, `.spago`, `archived`,
`.cache`, `__pycache__`, and anything starting with `.`.

Skipped files: `_TEMPLATE.md`, `INDEX.md`, `README.md`.

## Endpoints

| Path | Content-Type | Description |
|------|-------------|-------------|
| `/` | `text/html` | Index page listing all feeds with entry counts |
| `/opml` | `text/x-opml` | OPML document for bulk subscription import |
| `/feeds/{slug}/atom.xml` | `application/atom+xml` | Individual Atom feed |

## Feed reader setup

1. Start the server: `worklog-server --root ~/projects`
2. Open <http://localhost:8384>
3. Download the OPML file and import it into your feed reader
4. Or subscribe to individual feeds via their `feed://` links

In **NetNewsWire**: File > Import Subscriptions > select the downloaded
`worklog-server.opml`.

## License

MIT
