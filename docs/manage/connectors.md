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
| Gmail                          | mail                        | a service account with delegation     |
| Google Meet                    | meetings, transcripts       | a service account with delegation     |
| Outlook Mail, Outlook Calendar | mail, events                | an Entra app                          |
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
saved. Register it with the service. The service must reach it from the
internet.

Keera Agents knows who wrote a message by their email address, so the bot
must be allowed to read it. Someone from outside your organisation is refused.

The agent gets the files sent with a message; see [Files](#files). On Teams,
only files sent in a one-to-one chat reach it; on Google Chat, only uploaded
files, not ones shared from Google Drive. Asked in a Slack thread, the agent
also reads what was said there since it last answered.

For this, a Slack app made from an older manifest needs the scopes
`channels:history`, `groups:history`, `mpim:history` and `files:read`: add
them under **OAuth & Permissions** and reinstall the app. A Teams app needs
**Upload and download files** turned on for its bot, in the Teams Developer
Portal.

On Slack, an agent bound to every channel (`*`) answers wherever it is asked,
but cannot post on its own, such as a schedule's result. Connect it to a channel
or to your direct messages with the bot instead: **Browse** lists both.

### Open WebUI

An Open WebUI connector lets people
[talk to agents in Open WebUI](../use/agents.md#open-webui). It has no webhook:
Open WebUI calls Keera Agents as it calls any model server, with a key you
choose.

Open WebUI names the person by their email address. So let people sign in to
Open WebUI only with your company's sign-in, or only with accounts you create.
Whoever holds the key can act as anyone in your organisation.

The connector's form lists the steps in Open WebUI. Two of them matter
later:

- Choose a model of Keera Gateway as the **External Task Model**. Agents do
  not write chat titles, tags or follow-ups.
- Turn on **Preload files** for each agent's model. Otherwise agents do not
  see attached files.

Any member may connect their own agents to it in the mode **Chat**.

### Code

Create a user of its own for your agents on GitHub or GitLab, and protect
your main branches as you would for a person. Agents push only to branches
that start with `keera/`, whatever the token allows.

### LinkedIn

**LinkedIn** posts as a person, and deletes those posts. Any LinkedIn app can
do this without review. LinkedIn does not let it read the feed, comments or
messages.

**LinkedIn Pages** posts as a company page, reads its posts and comments,
replies as the page, and shows its followers and reach. It needs LinkedIn's
**Community Management API**, which LinkedIn reviews before your app may use
it. Connect it to one page. The person signed in must be an admin of that page.

A LinkedIn token lasts 60 days. Without the Community Management API, LinkedIn
gives no way to renew it, so people then connect their account again, or you
paste a new token.

### Files

Agents read files in folders, in chats and attached to emails in Gmail and
Outlook. They read PDFs page by page, Word documents, PowerPoint presentations
slide by slide, and Excel workbooks sheet by sheet, up to 25 MiB, and other
files up to 4 MiB. In a presentation they see the text and the speaker notes,
but not pictures or charts. In a workbook they see what the cells hold, with
dates as dates, but not the formulas. They cannot read a scanned PDF, a file
that needs a password, or an old `.xls` workbook or `.ppt` presentation.

Agents whose model has [Vision](models.md#capabilities) also see PNG, JPEG,
GIF and WebP images, up to 25 MiB. They cannot see HEIC photos from iPhones;
save them as JPEG instead.

On OneDrive and SharePoint, agents also search a folder and the folders in it,
by file name and by the words in the files. A new file can take a few minutes
to show up. Search needs the Graph permission `Files.Read.All` or
`Sites.Read.All`. It does not work with `Sites.Selected`. When each person
signs in with their own account, an agent finds only what that person may
open.

**S3 storage** works with any S3-compatible store, such as MinIO, Cloudflare
R2 or Amazon S3. A folder is a bucket and a path in it, such as
`invoices/2026/`. Name a bucket in the connector to keep agents to it. S3
cannot search. A watch lists its folder
each time, so it sees the first 20,000 files only.

### Google Docs, Sheets and Slides

On Google Drive, agents read a Google Doc with its headings, lists and tables,
a Sheet tab by tab, and a presentation slide by slide, with its speaker notes.
To change them, add the connector for each:

- **Google Docs**: add text, with headings, lists, bold, italic and links;
  replace text; create documents.
- **Google Sheets**: read, write, clear and format cells; add rows; add,
  rename, freeze and delete tabs; create spreadsheets.
- **Google Slides**: replace text; add and delete slides; create
  presentations.

A service account changes the files shared with it, but cannot create any:
it has no storage of its own. To create files, let it act as a user, or let
each person sign in with their own account. Either way, connect the agent to
every file (`*`). Agents also find files by name.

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

## Connect an agent

On an agent's or workspace's **Connectors** tab, its owner or an
administrator clicks **Connect**. They pick the connector, what it may
reach there, such as a channel, a folder, a repository or a Jira project, and
a mode:

![Adding a connector to an agent, in the mode Read](../assets/images/add-connector.webp){ .screenshot }

| Mode                         | What the agent may do                                    | Workspaces |
| ---------------------------- | -------------------------------------------------------- | ---------- |
| **Chat**                     | answer messages in a chat, or in Open WebUI              | no         |
| **Watch**                    | take each new or changed file in a folder as a task      | no         |
| **Files**                    | read and write files in a folder                         | yes        |
| **Repository**               | clone, push `keera/` branches and open pull requests     | yes        |
| **Read**, **Read and write** | look things up in a service, and with write, change them | yes        |

Every tool stays within what the connection names. A connector's page shows
which agents use it.

!!! warning "Shared folders"

    A member may connect their own agent to any folder a shared connector
    reaches. The agent then reads its files, even ones the member could not
    open. So give a shared file connector only folders everyone may read, or
    let each person sign in with their own account.

A member may connect their agent only to a chat where no one else's agent
listens. An administrator can add more.
