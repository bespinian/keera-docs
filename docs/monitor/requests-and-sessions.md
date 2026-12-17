# Requests and sessions

## Requests

**Requests** is the request log: one row per request, newest first. Filter it
by model, project, key, person, status or outcome, or search for a request id.
Click a column such as **Cost (CHF)** or **Tokens** to rank the whole time
window by it.
**Live** shows new requests as they arrive, and **CSV** downloads them.

A copy that a router's [mirror step](../manage/routers.md#mirror-a-model) sent
is marked **Mirror**, and the client never saw its answer. Copies count in
the totals, as they are paid for. When a router mirrors, a filter appears:
pick **Sent by clients** to leave copies out, or **Mirror copies** to see
only them.

![The request log](../assets/images/requests.webp){ .screenshot }

Click a request to open it. It shows who sent it, which model answered,
the tokens and cost, and where the time went: in the gateway, in each filter
and in the model.

![One request, with where the time went](../assets/images/request-detail.webp){ .screenshot }

Every refusal is logged with the message the tool received. Members see their
own on [My access](../use/my-access.md) too.

### Failures on the command line

`keera failures` lists the requests that failed, with what the model or the
gateway said:

```sh
keera failures                   # failed
keera failures --kind refused    # refused by the gateway
keera failures --kind all        # also refused and interrupted ones
keera failures --status 502      # one status, or a class such as 4xx
```

A failed copy from a mirror step shows `(mirror)` after its model.

## Sessions

A coding agent turns one instruction into thirty or forty requests. A
**session** groups them, so you can see what the instruction cost: "CHF 1.20,
eleven minutes, 41 requests".

![The sessions screen](../assets/images/sessions.webp){ .screenshot }

Click **Cost (CHF)**, **Tokens**, **Requests** or **Duration** to find the
sessions worth a closer look.

Opening a session shows its requests in order, with one bar per request,
sized by cost. Even bars are an agent at work. A long row of identical small
bars is an agent going in circles. A red bar is where it went wrong.

![One session](../assets/images/session-detail.webp){ .screenshot }

A session of an agent in [Keera Agents](../use/agents.md) has a
**Keera Agents** link at the top, which opens the agent. The agent's key on
**API keys** has the same link.

### How Keera finds a session

Requests belong to one session when they are part of the same conversation
and no more than 30 minutes apart.

- Claude Code sends its own session id, so its sessions are exact.
- Other tools can send one session id per conversation in a header; see
  [The API](../use/api.md#headers-you-can-send).
- Otherwise, Keera recognises the conversation by its key and first message.
  Two conversations that start alike can merge. Keera stores only a short hash
  of the message, never the text.

### On the command line

```sh
keera session list                     # the most expensive sessions of the last 7 days
keera session list --sort requests     # the sessions that would not stop
keera session list --unhappy           # only the ones with problems
keera session show <request-id>        # one session, from start to end
```
