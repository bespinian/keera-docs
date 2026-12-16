# Workspaces

A **workspace** is a machine of your own in [Keera Agents](agents.md), with a
coding agent. You work in it from your browser, or over SSH from your editor.
Only you get in.

Its coding agent calls models through Keera Gateway with a key in your name,
under [your guardrails](../get-started/concepts.md#chat-and-agents). The key
never enters the workspace, so it cannot be copied out.

## Create a workspace

In Keera Agents, open **Workspaces** and click **Create workspace**. Choose what
it opens in:

- **Terminal**: pi, the coding agent, in a terminal in your browser.
- **VS Code**: VS Code in your browser, with the Cline coding agent.

Then give it a name, the model the coding agent starts with, and its machine.
Only models with [Tool calling](../manage/models.md#capabilities) work. Only
administrators choose its project; otherwise it is the first project. Both
coding agents come set up with that model. You can switch between
**Terminal** and **VS Code** later; your files stay.

![The Create workspace form, after choosing VS Code](../assets/images/new-workspace.webp){ .screenshot }

Or, with the [`keera` CLI](../reference/cli/commands.md#keera-workspace):

```sh
keera workspace create api --vscode
```

An administrator can create a workspace for someone else, such as a new
colleague. It is theirs from the start.

## Get in

**Connect** on the workspace's page shows these commands with its name filled
in:

```sh
keera workspace open api           # in your browser, until Ctrl+C
keera workspace forward api 3000   # a port in it, such as a dev server
keera workspace configure-ssh      # once per computer
ssh api.keera                      # ssh, scp, VS Code Remote-SSH, JetBrains
```

`configure-ssh` adds your computer's SSH key to your account. **Your SSH
keys** on the **Workspaces** page lists them, and removes one you no longer
use.

Each connection goes through Keera Agents with your `keera login`. Nothing
else reaches the workspace. In a **Terminal** workspace, `ssh` joins the same
pi session the browser shows.

Your home folder is in the workspace's disk, so tools you install with
`npm install -g` or `pip` stay. VS Code opens `~/Projects`.

## Services and skills

On the workspace's **Tools** tab, under **Services**, add a folder, repository
or service, as for an [agent](../manage/connectors.md#connect-an-agent). Its
tools act for you. Git pushes through a connector only to
[`keera/` branches](../manage/connectors.md#code).
To push in your own name, add your own credentials in the workspace.

On the same tab, give its coding agent
[skills](skills.md#give-it-to-an-agent).

## MCP servers

The coding agent has the [MCP servers](../manage/mcp.md) its project allows,
also those added later. To give it only some, remove the others under
**Services** on the **Tools** tab; the coding agent sees the change within
five minutes.

Each MCP server shows as a server of its own, named `keera-<alias>`. A server
called `keera` holds the tools of the workspace's connectors. Turn off those
you do not need in Cline's MCP servers view; they stay off.

## Sleep, stop and delete

- A workspace nobody is connected to goes to sleep after two hours. Programs
  in it stop, but its files stay. Connecting wakes it.
- **Stop** stops its machine and keeps its files. **Start** runs it again.
- **Restart** gives it a new machine and keeps its files. Programs in it stop,
  and so does your connection.
- **Delete workspace**, in **Settings**, deletes its machine and every file in
  it, and revokes its key.

`keera workspace cost api` shows what it cost this month; see
[Billing](../manage/billing.md#agents-and-workspaces).

Administrators see, stop and delete every workspace in the organisation, and
change its **Tools** tab, but cannot get in. Other members do not see them.
