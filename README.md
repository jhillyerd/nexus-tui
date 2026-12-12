# nexus-tui

> **Experimental** — `nexus-tui` is under active development. It is a fork of [maki](https://github.com/tontinton/maki) being pruned down to a thin terminal client for Nexus; see [PLAN.md](PLAN.md) for current status.

A native Rust TUI client for Nexus built on [ratatui](https://ratatui.rs). It pairs with a Nexus server, renders a thread's event stream, and optionally serves local environment tools from the directory it is launched in.

## Building

Requires Rust 1.99+ (or Nix with flakes).

```sh
# Build / install from a checkout
cargo install --locked --path .

# Or with Nix
nix build
```

## Usage

```sh
# Pair with a Nexus server and connect
nexus-tui http://<server>/pair/<code>

# Reconnect using the stored credential
nexus-tui

# Join read-only (events and chat input, no local tool execution)
nexus-tui --role viewer

# Remove stored credentials for this node
nexus-tui --reset
```

Credentials are stored in `${XDG_STATE_HOME:-$HOME/.local/state}/nexus/` (mode `0600`).

When joined with the default `env` role, the node executes `bash`, `read_file`, `write_file`, and `list_dir` calls routed to it in the current working directory with no sandbox.

### Environment variables

| Variable | Description |
| --- | --- |
| `NEXUS_NODE` | Node name (defaults to `<user>-<host>`) |
| `NEXUS_ROLE` | `env` (default) or `viewer` (overrides `--role`) |
| `NEXUS_URL` | Server URL used to disambiguate stored credentials |
| `NEXUS_THREAD` | Thread ID override or disambiguator |
| `NEXUS_PAIR_URL` | Pairing URL (overrides the positional argument) |
| `NEXUS_ENV_TIMEOUT_MS` | Per-call tool timeout in ms (default `60000`, min `1000`) |
| `NEXUS_ENV_MAX_OUTPUT_BYTES` | Tool output cap in bytes (default `262144`, min `1024`) |

### Exit codes

- `0` — clean exit
- `2` — pairing or connection failure
- `4` — stored credential rejected (`401`); re-pair with a new pairing URL

## Development

```sh
just check   # cargo check across the workspace
just test    # cargo nextest run --workspace
just ci      # fmt-check, clippy, tests, machete
```

## License

MIT — see [LICENSE](LICENSE). Forked from [maki](https://github.com/tontinton/maki).
