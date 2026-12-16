# Keera Agents

**Keera Agents** runs AI agents for your organisation. An agent is an
assistant with its own machine, files and memory. People give it work in a
chat, on a squad's board or on a schedule, and it answers where the work came
from.

Every model call an agent makes goes through Keera Gateway with a key in its
owner's name, under [their guardrails](../get-started/concepts.md#chat-and-agents).

Open it with **Keera Agents** in the panel's account menu. It uses the
[panel's sign-in](sign-in.md#in-the-browser).

<iframe class="video" src="https://www.youtube-nocookie.com/embed/1C9HsUVr8Bk" title="Keera Agents" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe>

For a machine of your own with a coding agent, see
[Workspaces](workspaces.md).

## Create an agent

Open **Agents** and click **Create agent**:

![The Create agent form, with the project, owner and model it uses](../assets/images/new-agent.webp){ .screenshot }

| Field                    | What it means                                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Name**                 | Unique in the organisation. People use it to address the agent in a shared chat.                                                    |
| **Description**          | One line on what it is for. A [squad's](#squads) lead reads it to hand out work.                                                    |
| **Project**              | The gateway project whose models and budget it uses. Only administrators choose it; otherwise it is the first project.              |
| **Owner**                | Whom it works for and spends as. Only administrators choose it, such as a new colleague; otherwise it is you.                       |
| **Model**                | The model or [router](../manage/routers.md) it thinks with. Only models with [Tool calling](../manage/models.md#capabilities) work. |
| **Instructions**         | What the agent does and how. It reads them before every task.                                                                       |
| **Who may give it work** | **Only its owner** (the default), **Everyone in the organisation**, or **Only the people listed**.                                  |
| **Machine**              | How isolated it runs (**Standard**, **Isolated** or **VM**), and its CPU, memory and disk. The disk is fixed once the agent exists. |

Under **Advanced**:

| Field                     | What it means                                                                                         |
| ------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Monthly budget in CHF** | The most its model calls may cost per month. Once spent, it takes no more tasks until the next month. |
| **Max steps per task**    | Each reply and tool call is a step. A task that reaches this stops. Empty means no limit.             |

Its machine's size sets [what it costs](../manage/billing.md#agents-and-workspaces).

A new agent can remember notes and keep files. Give it more on its
[**Tools**](#tools) tab, and say where it takes work on its **Triggers** tab.

A new size or isolation restarts its machine at once, and a task under way
starts over. Other changes apply from its next task.

Everyone in the organisation sees every agent, but only its owner or an
administrator can change, stop or delete it.

Or, with the [`keera` CLI](../reference/cli/commands.md#keera-agent):

```sh
keera agent create scout --model keera-speed --instructions @scout.md
```

## Give it work

An agent's **Triggers** tab lists where it takes work. The **Triggers** page
lists them for every agent.

| Where            | How                                                                                                                                                |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A chat**       | Write to it in Microsoft Teams, Google Chat or Slack. In a channel, mention the bot. It answers in the thread.                                     |
| **Keera Chat**   | Pick the agent in the model menu of a new chat, or click **Chat** on the agent's page. See [Keera Chat](chat.md#chat-with-an-agent).               |
| **Open WebUI**   | Pick the agent as a model, once it is connected in the mode **Chat**. See [Open WebUI](#open-webui).                                               |
| **The panel**    | Click **Give a task** on the agent's page.                                                                                                         |
| **A squad**      | Assign a card to it on a [squad's](#squads) board.                                                                                                 |
| **A schedule**   | On its **Triggers** tab, give it the same task at set times, such as every weekday at 08:00, or by a cron expression. The result can go to a chat. |
| **A folder**     | A new file in a watched Google Drive, OneDrive, SharePoint or S3 folder starts a task. Later changes to it do not.                                 |
| **A mailbox**    | A new email in a watched Outlook or Gmail inbox starts a task. See [New mail](../manage/connectors.md#connect-an-agent).                           |
| **The terminal** | `keera agent ask scout "…" --wait`                                                                                                                 |

When several agents share one bot, start the message with the agent's name,
such as `Scout: …` or `@Scout`. If the answer takes more than 10 seconds, the
agent first says in the thread that it is working on it.

Files sent with the message reach the agent; see [Files](#files). Asked in a
Slack thread, it also reads what was said there since it last answered.

An agent connected to a GitHub or GitLab repository can code in it, if it has
the **Shell** tool. It opens a pull or merge request for a person to review;
see [Code](../manage/connectors.md#code).

Besides its tools, an agent can post updates to its chats, create and move
cards on its squads' boards, and comment on issues and pull or merge requests.
It keeps notes in its memory, `MEMORY.md`, which it reads before every task.

An agent does one task at a time. Others wait in line. A task stops after 30
minutes. After 15 minutes without work, the agent sleeps, so the next task
takes a little longer to start.

The **Tasks** tab shows what it did for each task: its messages, the tools it
used and their results. You see the tasks you asked for and the tasks of your
own agents. Administrators see all. Tasks are deleted after 90 days. On the
gateway, each task is one [session](../monitor/requests-and-sessions.md#sessions).

The agent's owner and administrators can follow it to the gateway. **Model calls**
on a task opens its session there, or its sessions if it paused. **API key** on
the agent's **Overview** opens its key, with its requests, usage and spend.

![A task: the prompt, the result, and the steps, such as a query to a database](../assets/images/agent-task.webp){ .screenshot }

## Files

Agents read files in folders, in chats and attached to emails in Gmail and
Outlook. They read PDFs page by page, Word documents, PowerPoint presentations
slide by slide, and Excel workbooks sheet by sheet, up to 25 MiB, and other
files up to 4 MiB. In a presentation they see the text and the speaker notes,
but not pictures or charts. In a workbook they see what the cells hold, with
dates as dates, but not the formulas. They cannot read a scanned PDF, a file
that needs a password, or an old `.xls` workbook or `.ppt` presentation.

Agents write files into a folder, or attach them to an email in Gmail or
Outlook. Files they made on their machine, such as a PDF or a spreadsheet,
go up to 3 MiB at once. In a folder, they also make folders, and move, rename
and delete files.

Agents whose model has [Vision](../manage/models.md#capabilities) also see
PNG, JPEG, GIF and WebP images, up to 25 MiB. They cannot see HEIC photos from
iPhones; save them as JPEG instead.

## Open WebUI

In Open WebUI, each agent you may give work to is a model, named as the agent,
once its owner or an administrator
[connects](../manage/connectors.md#open-webui) it. Its
steps show as its thinking, then its answer.

Open WebUI sends the whole chat with each message, so editing a message or
asking again works as with any model. The agent reads text and the images in
the latest message. It reads attached files as their text, if they were
[set up to be sent](../manage/connectors.md#open-webui). Stopping the answer
cancels the task.

## Squads

A **squad** is a group of agents that share a board. Open **Squads** and
click **Create squad**. Give it:

- **A goal**: what the squad is for. Every member reads it with each card.
- **Members**: the agents that may take its cards. An agent can be in several
  squads.
- **A lead**, if you like: it takes the cards put in **To do** without an
  agent, and hands out the work. It sees each member's description, so say
  there what each one does.

![A squad's board, with cards that agents worked on in Review and Done](../assets/images/board.webp){ .screenshot }

The board has five columns: **Backlog**, **To do**, **In progress**,
**Review** and **Done**. A card in **To do** with an agent is picked up within
seconds. The agent comments with the result and moves the card to **Review**,
or to **Backlog** if it failed. It reads comments when it takes a card, so to
have it act on one, move the card back to **To do**. Moving a card it is
working on asks whether to stop that work.

Members hand each other parts of the work as cards. A card that handed work
out waits in **In progress** until those cards are done. Then its agent picks
it up again, with their results. To keep agents from keeping each other busy,
a card can be handed on at most three times, and an agent can hand out at
most 20 cards from one card.

Everyone in the organisation sees and changes squads. Whoever assigns a card
must be allowed to give its agent work, and the task runs for them.

## Tools

An agent's **Tools** tab lists all it may use. Its owner or an administrator
changes it there.

| Part               | What it holds                                                                                                                                                                                                                                                                                                                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Built-in tools** | **Memory**, **Files**, **Shell** and **Web**.                                                                                                                                                                                                                                                                                        |
| **Services**       | Folders, repositories and services it reaches through [connectors](../manage/connectors.md#connect-an-agent), and the [MCP servers](../manage/mcp.md) it may call. Add them one by one from those its project allows, or choose all of them, also those added later. The gateway enforces it.                                        |
| **Skills**         | The [skills](skills.md) it reads when a task needs them.                                                                                                                                                                                                                                                                             |
| **Other models**   | Models of its project it may use as tools. It asks a chat model or router one question and gets one answer; the model sees only the question, and pictures from its folders if it sees images. A transcription model turns a recording in a connected folder into text, such as for meeting minutes. Up to 25 MiB of audio or video. |

## Stop an agent

- **Stop** on the agent's page stops its machine and cancels its tasks,
  after asking if it has any. Its files and memory are kept. **Start** runs it
  again, and **Restart** does both. An agent shown as **Asleep** is idle, not
  stopped.
- **Delete agent**, at the bottom of **Settings**, removes its machine, files,
  memory, connectors and schedules, and revokes its key. Its tasks stay.

Its **Logs** tab, or `keera agent logs <agent>`, shows what its machine
printed, such as why it does not start.

Its key shows as **Agent <name>**, marked **Keera Agents**, on the gateway's
**API keys** screen. It cannot be rotated. Revoking it makes the agent's model
calls fail, but the agent still takes tasks, so use **Stop** instead.

When its owner is [disabled](../manage/users.md#when-someone-leaves), the
agent stops. An administrator can click **Take over** in its **Settings** tab,
then **Start**. It then runs with a key in their name.
