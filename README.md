# Spaze

![Rust](https://img.shields.io/badge/rust-1.85+-dea584?logo=rust)
![Status](https://img.shields.io/badge/status-pre--alpha-orange)
![License](https://img.shields.io/badge/License-Apache%202.0-green)
![TUI](https://img.shields.io/badge/TUI-ratatui-cba6f7)

A team chat that lives in the terminal and that you host yourself. Notes and
todos are part of the chat: you capture them inline while you talk.

![two people chatting in the spaze TUI](docs/screenshots/chat.png)

**Status: pre-alpha.** Phase 1 of 8 is complete. Two terminals can chat
through a local server. Accounts, persistence and search are not built yet.
The sections below keep the two apart.

## Why

Slack and Discord work well until you want to run your own. Mattermost and
Rocket.Chat are heavy to host. Spaze aims to be one static binary that is
easy to self-host and pleasant to use from a terminal.

## Works today

- **Chat between terminals.** A server and any number of clients, over a
  plain WebSocket on the local machine.
- **A full TUI client.** Sidebar, tab strip, room header, message timeline
  and input box, built with `ratatui` in the Catppuccin Mocha theme.
- **Vim modes and the mouse.** Normal and Insert modes, `hjkl` and arrow
  keys in the sidebar, mouse clicks to focus, `Ctrl+u` and `Ctrl+d` to
  scroll half a page.
- **Slash commands.** `/quit`, `/help`, `/me` and `/clear`. The input turns
  green or red while you type, to show if the command is valid.
- **113 tests.** `cargo test --workspace` runs them.

## Planned

These are designed in [DESIGN.md](./DESIGN.md) and not built.

- SQLite persistence, more than one space and room, reconnect with catch-up,
  TLS (phase 2)
- GitHub OAuth Device Flow and one Ed25519 key for each device (phase 3)
- Themes, markdown and syntax highlighting (phase 4)
- File upload and previews (phase 5)
- Inline `#note` and `#todo` capture, pins, server-side full-text search
  with SQLite FTS5 (phase 6)
- Links to GitHub repos (phase 7)
- Docker image, deployment guide, Homebrew tap (phase 8)

## Run it

You need Rust 1.85 or newer. Use three terminals: one server and two
clients.

```bash
# Terminal 1
cargo run --bin spaze-server

# Terminal 2
cargo run --bin spaze -- --name andreas

# Terminal 3
cargo run --bin spaze -- --name beth
```

The server listens on port 9876. `--port` changes it. The client connects to
`ws://127.0.0.1:9876/`. `--server` changes that. `--name` defaults to
`$USER`.

## Keys

| Key | Action |
|-----|--------|
| `i` | Insert mode: type a message |
| `Enter` | Send the message, or open the selected room in the sidebar |
| `Esc` | Back to Normal mode |
| `h` `j` `k` `l`, arrows | Move in the sidebar |
| `Tab` | Switch between the room and the help tab |
| `Ctrl+u` `Ctrl+d` | Scroll half a page |
| `Ctrl+B` | Show or hide the sidebar |
| `?` | Help |
| `q`, `Ctrl+C` | Quit |

## Repository layout

```
spaze-proto/      Wire protocol types
spaze-server/     The daemon (the spaze-server binary)
spaze-client/     The TUI client (the spaze binary)
spaze-commands/   Slash command and inline tag registry
spaze-crypto/     Placeholder for device keys (phase 3)
spaze-storage/    Placeholder for SQLite persistence (phase 2)
```

## Documentation

- [DESIGN.md](./DESIGN.md): architecture, scope and the decisions that are
  locked.

## Contributing

Spaze does not take outside contributions yet. Issues open when the MVP
works.

## License

Apache-2.0. See [LICENSE-APACHE](./LICENSE-APACHE).
