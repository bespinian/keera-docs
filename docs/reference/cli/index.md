# The keera CLI

`keera` does everything the panel does, from a terminal. It works with Keera
Gateway, and with the agents and workspaces of Keera Agents.
[Sign in](../../use/sign-in.md#in-the-terminal) says how to install it.
[Commands](commands.md) lists every command and flag, and
`keera help <command>` shows the same in the terminal.

## Which gateway and organisation

A command talks to the first of these:

1. `--url`
2. `KEERA_CONTROL_URL`
3. the gateway you last signed in to with `keera login`
4. <https://gateway.keera.ch>

It acts on the organisation chosen with `keera org switch`, or on
`KEERA_ORG` for one shell or pipeline:

```sh
KEERA_ORG="Example Bank" keera usage --by project
```

`keera agent`, `keera task`, `keera schedule` and `keera workspace` find
Keera Agents through the gateway, and use the same sign-in.

`keera whoami` shows which gateway, organisation and credential are in use.

## Settings it reads

| Variable            | What it is                                                       |
| ------------------- | ---------------------------------------------------------------- |
| `KEERA_CONTROL_URL` | the gateway to talk to                                           |
| `KEERA_ORG`         | the organisation to act on                                       |
| `KEERA_CONFIG_DIR`  | where sign-ins are stored                                        |
| `CLAUDE_CONFIG_DIR` | where `keera connect claude-code` writes, instead of `~/.claude` |

## In scripts

- Every listing command takes `--json` for machine-readable output.
- Commands that ask for confirmation take `--yes`.
- Secrets can be read from standard input with `@-`, so they stay out of the
  shell history: `keera mcp set github --api-key @-`. `@path` reads a file.
- `--color=never` or `NO_COLOR` turns colours off.
