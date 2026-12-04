# apple-mail-mcp

A coding-agent plugin that gives your agent fast access to **Apple Mail** on
macOS, backed by [`apple-mail-mcp`](https://github.com/imdinu/apple-mail-mcp)
(imdinu).

The server reads Mail's on-disk store and keeps a SQLite FTS5 index of message
bodies, so search stays fast on large mailboxes where AppleScript-based servers
time out. The plugin starts it with `--watch`, so the index updates as new mail
arrives.

## Requirements

- macOS with Mail.app configured.
- [uv](https://docs.astral.sh/uv/) on your `PATH` (the server runs via `uvx`).
- Full Disk Access for the process that launches the agent (see
  [Permissions](#permissions)).

## Install

Claude Code:

```
/plugin marketplace add rkiyanchuk/agent-plugins
/plugin install apple-mail-mcp@agent-plugins
```

oh-my-pi:

```
/marketplace add rkiyanchuk/agent-plugins
/marketplace install apple-mail-mcp@agent-plugins
```

(Or point the marketplace at a local clone during development:
`/plugin marketplace add /path/to/agent-plugins`.)

## Permissions

Mail data lives in `~/Library/Mail`, which macOS protects through TCC. Grant
**Full Disk Access** to the app that launches the agent (your terminal, or the
desktop client) under **System Settings → Privacy & Security → Full Disk
Access**, then restart it. Actions that go through Mail.app itself may also
trigger an **Automation** prompt; allow it.

The first run builds the search index (`~/.apple-mail-mcp/`); on a large
mailbox this can take a while. To build it ahead of time:

```sh
uvx apple-mail-mcp index
```

## What you get

The `apple-mail` MCP server exposes:

- **Accounts and mailboxes** — list accounts and their mailboxes.
- **Emails** — list and filter emails in a mailbox; read one with full content.
- **Search** — full-text search across accounts and mailboxes via FTS5.
- **Extraction** — save attachments to disk; extract links from HTML bodies.

None of the tools send, move, or delete mail.

## Notes

- The same binary works as a CLI (`uvx apple-mail-mcp search …`,
  `… status`, `… rebuild`); run `uvx apple-mail-mcp --help` for details.
- Optional settings go in `~/.apple-mail-mcp/config.toml`
  (`uvx apple-mail-mcp init` writes a commented template).

## Credits

- MCP server: [`apple-mail-mcp`](https://github.com/imdinu/apple-mail-mcp), by
  imdinu.

## License

MIT — see [LICENSE](../LICENSE).
