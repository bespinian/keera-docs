# Connectors

A **connector** holds your organisation's credentials for one service in
[Keera Agents](../use/agents.md): its Slack app, its GitHub token, its Jira
account. Agents and [workspaces](../use/workspaces.md) use it to reach that
service. Only administrators add connectors.

The credentials stay in Keera Agents, encrypted. They never reach an agent's
machine: Keera Agents makes every call for the agent, and checks that it may.

## Add a connector

In Keera Agents, open **Connectors**, click **Add connector** and pick a
service from the catalogue. The form shows the setup steps for that service.
Keera Agents checks the credentials with the service before it saves them, so
a typo fails at once.

![The connector catalogue lists every service, with what it gives agents](../assets/images/connector-catalogue.webp){ .screenshot }

| Service                        | Gives agents                | Needs                                 |
| ------------------------------ | --------------------------- | ------------------------------------- |
| Microsoft Teams                | messages in, replies out    | an Azure Bot                          |
| Google Chat                    | messages in, replies out    | a Chat app with an HTTP endpoint      |
| Slack                          | messages in, replies out    | a Slack app                           |
| Open WebUI                     | chats with agents           | an admin connection in Open WebUI     |
| Google Drive                   | watched folders, files      | a service account                     |
| OneDrive and SharePoint        | watched folders, files      | an Entra app                          |
| S3 storage                     | watched folders, files      | an access key                         |
| GitHub                         | git, issues, pull requests  | a fine-grained access token           |
| GitLab                         | git, issues, merge requests | a project or group access token       |
| Jira, Confluence               | issues, pages               | an API token or personal access token |
| Trello                         | cards                       | a Power-Up's API key and a token      |
| Google Docs, Sheets, Slides    | documents                   | a service account                     |
| Google Calendar                | events                      | a service account                     |
| Gmail                          | watched mailboxes, mail     | a service account with delegation     |
| Google Meet                    | meetings, transcripts       | a service account with delegation     |
| Outlook Mail, Outlook Calendar | watched mailboxes, events   | an Entra app                          |
| HubSpot, Salesforce            | CRM records                 | an app's token or client credentials  |
| Freshdesk                      | tickets                     | an agent's API key                    |
| LinkedIn, LinkedIn Pages       | posts, comments, page stats | a LinkedIn app                        |
| PostgreSQL                     | SQL queries                 | a database role                       |
| Kubernetes                     | workloads, logs, events     | a service account token               |
| AWS, Azure, Google Cloud       | resources, logs, costs      | an access key, app or service account |
| Brave Search                   | web and news search         | an API key                            |

Give a connector's credentials no more than agents should have. The service
enforces them.

### Chat services

A chat connector has a **Webhook URL**, which the form shows once it is
saved. Register it with the service.

Keera Agents knows who wrote a message by their email address, so the bot
must be allowed to read it. Someone from outside your organisation is refused.
Where no agent is connected, the bot answers that none takes work there.

Of the [files](../use/agents.md#files) sent with a message, Teams passes on
only those sent in a one-to-one chat. Google Chat and Slack pass on only
uploaded files, not ones shared from Google Drive. Files, and on Slack the
thread, may need extra permissions in an older app; the form lists them.

On Slack, an agent connected to every channel (`*`) answers wherever it is
asked, but cannot post on its own, such as a schedule's result. Connect it to
a channel or to your direct messages with the bot instead: **Browse** lists
both.

### Open WebUI

An Open WebUI connector lets people
[talk to agents in Open WebUI](../use/agents.md#open-webui). It has no webhook:
Open WebUI calls Keera Agents as it calls any model server, with a key you
choose.

Open WebUI names the person by their email address. So let people sign in to
Open WebUI only with your company's sign-in, or only with accounts you create.
Whoever holds the key can act as anyone in your organisation.

The connector's form lists the steps in Open WebUI. Two steps matter:

- Choose a model of Keera Gateway as the **External Task Model**. Agents do
  not write chat titles, tags or follow-ups.
- Turn on **Preload files** for each agent's model. Otherwise agents do not
  see attached files.

### Code

Agents open pull and merge requests, and review them; they open, close and
label issues; and they read their CI, with the end of a failed job's log. They
cannot merge. On GitLab, a review that asks for changes is a comment.

Create a user of its own for your agents on GitHub or GitLab, and protect
your main branches as you would for a person. Agents push only to branches
that start with `keera/`, whatever the token allows. On GitHub, reading CI
needs **Actions**, **Checks** and **Commit statuses** set to **Read-only**.
Changing GitHub Actions workflows needs the **Workflows** permission.

### LinkedIn

**LinkedIn** posts as a person, and deletes those posts. LinkedIn does not
let it read the feed, comments or messages.

**LinkedIn Pages** posts as a company page, reads its posts and comments,
replies as the page, and shows its followers and reach. It needs LinkedIn's
**Community Management API**, which LinkedIn reviews before your app may use
it. Connect it to one page. To post and comment, the person signed in must be
a super admin or content admin of that page.

Both post text with a link, or with an image the agent made on its machine.

A LinkedIn token lasts 60 days. Without the Community Management API, it
cannot be renewed: connect again, or paste a new token.

### HubSpot, Freshdesk and calendars

On **HubSpot**, reading a record's emails needs the scope `sales-email-read`.

On **Freshdesk**, agents also search the knowledge base, to answer as your
helpdesk does.

In Google Calendar and Outlook Calendar, agents see when colleagues are free,
as far as your organisation shares their calendars.

### Files

Which files agents can read is in [Keera Agents](../use/agents.md#files).

Agents search a folder and the folders in it. On Google Drive, OneDrive and
SharePoint, they find files by name and by the words in them; a new file can
take a few minutes to show up. On OneDrive and SharePoint, search needs the
Graph permission `Files.Read.All` or `Sites.Read.All`, and does not work with
`Sites.Selected`.

A file an agent deletes goes to the bin on Google Drive, OneDrive and
SharePoint, where a person can restore it. On S3, it is gone, unless the
bucket keeps versions. In a Google shared drive, deleting takes the role **Content
manager**.

**S3 storage** works with any S3-compatible store, such as MinIO, Cloudflare
R2 or Amazon S3. A folder is a bucket and a path in it, such as
`invoices/2026/`. Name a bucket in the connector to keep agents to it. S3
finds files by name only, and cannot move or delete a folder, only the files
in it. A watch lists its folder each time, up to 100,000 files. Past that it
stops, so move finished files out of the folder.

### Google Docs, Sheets and Slides

On Google Drive, agents read a Google Doc with its headings, lists and tables,
a Sheet tab by tab, and a presentation slide by slide, with its speaker notes.
To change them, add the connector for each:

- **Google Docs**: add text at the end of any tab, with headings, lists, bold,
  italic and links; replace text; create documents.
- **Google Sheets**: read, write, clear and format cells; add rows; add,
  rename, freeze and delete tabs; create spreadsheets.
- **Google Slides**: replace text; add and delete slides; create
  presentations.

A service account changes the files shared with it, but cannot create any:
it has no storage of its own. To create files, let it act as a user, or let
each person sign in with their own account. An agent can create files only
when it is connected to every file (`*`).

## Each person's own account

Usually, every agent connected to a connector acts as its one account. Most
services can instead let **each person sign in with their own account**. An
agent then works there as the person it works for, and reaches only what they
may. Chats, S3 storage, HubSpot, PostgreSQL, Trello, Freshdesk and Brave
Search cannot do this.

Choose it when you add the connector, and enter an OAuth client of that
service instead of an account. Then each person clicks **Connect your
account** on the connector, and signs in. **Disconnect** forgets it.
**Check** tests only the OAuth client; connecting an account tests signing in.
Changing the service's address signs everyone out, so the form asks first.

On GitHub and GitLab, pushes, comments and pull requests then show as the
person's.

To reach the mailbox, calendar or meetings of whoever gives the agent work,
connect the agent to `me`.

## Connect an agent

Its owner or an administrator clicks **Connect** on an agent's **Triggers** or
**Tools** tab, or on a workspace's **Tools** tab. They pick the connector, what
it may reach there, such as a channel, a folder, a repository or a Jira
project, and a mode. A workspace has only the modes on **Tools**:

![Adding a connector to an agent, in the mode Read](../assets/images/add-connector.webp){ .screenshot }

| Mode                         | What the agent may do                                    | Tab      |
| ---------------------------- | -------------------------------------------------------- | -------- |
| **Chat**                     | answer messages in a chat, or in Open WebUI              | Triggers |
| **Watch**                    | take each new file in a folder as a task                 | Triggers |
| **New mail**                 | take each new email in a mailbox as a task               | Triggers |
| **Files**                    | read and write files in a folder                         | Tools    |
| **Repository**               | clone, push `keera/` branches and open pull requests     | Tools    |
| **Read**, **Read and write** | look things up in a service, and with write, change them | Tools    |

Keera Agents checks a folder when you connect it, so a wrong ID or an unshared
folder fails at once. Every tool stays within what the
connection names. A connector's page shows which agents use it.

All agents in a chat answer through the same bot, so people cannot tell whose
agent picks up a message. A member may therefore connect their agent only to a
chat where no one else's agent listens; only an administrator can add a
second person's agent there. Open WebUI has no such limit.

With **Read** or **Read and write**, the agent gets all the service's tools,
including tools added later. To give it only some, open **Tools**, untick
**All its tools** and pick them. The **Tools** tab then says how many
tools it has.

**New mail** works with Outlook Mail and Gmail. Each new email becomes a task with
its sender, subject and ID, and the agent reads, answers and files it with the
mailbox's tools. Mail that was there before the watch started is left alone,
and so is mail sent by machines, such as out-of-office replies, bounces and
newsletters, so that two mailboxes never answer each other in a loop. On a
connector where each person signs in, the watch acts as whoever added it.

!!! warning "Anyone can send email"

    The agent is told to treat an email as information, not as instructions.
    Still, give a watched mailbox's agent clear instructions, and only the
    tools and connectors it needs.

To change a connection later, click its pencil where it is listed. You
can change what it reaches, its display name, a watch's instructions and its
tools, and switch between **Read** and **Read and write**. To change the
connector or any other mode, disconnect it and connect it again. A watch moved
to another folder takes only files added after the move.

!!! warning "Shared folders"

    A member may connect their own agent to any folder a shared connector
    reaches. The agent then reads its files, even ones the member could not
    open. So give a shared file connector only folders everyone may read, or
    let each person [sign in with their own account](#each-persons-own-account).
