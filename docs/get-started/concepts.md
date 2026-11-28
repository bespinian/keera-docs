# Key concepts

## Organisations, projects and keys

Keera has three levels:

```mermaid
flowchart TB
  org["Organisation<br>Example Bank"] --> p1["Project<br>Payments Platform"]
  org --> p2["Project<br>Mobile App"]
  p1 --> k1["Key<br>Ada's laptop"]
  p1 --> k2["Key<br>CI pipeline"]
  p2 --> k3["Key<br>Ben's laptop"]
```

- An **organisation** is one company or customer. It has its own people,
  models, keys and settings. Nothing is shared between organisations.
- A **project** groups keys, usually by team or product. A new organisation
  starts with a project called `default`.
- An **API key** is what a tool sends with each request. Every key belongs to
  one project, and usually to one person.

## Models and aliases

Tools never name a model directly. They name an **alias**, such as
`keera-speed`. An administrator decides which model is behind each alias. So
you can switch to a newer model, or move it to another server, and nobody has
to change their settings.

A **hosted** model runs at a provider, such as Anthropic, from the
[model catalogue](../manage/models.md#add-a-hosted-model). **Your own** model
runs on a server you run.

A **private** model runs inside the gateway's private network. Prompts sent to
any other model leave that network.

## Guardrails

A **guardrail** says what an organisation, a project or a key may do: which
models it may use, its budgets and rate limits, a system prompt, filters and
MCP tools. A level can only narrow what the level above allows; see
[How levels combine](../manage/guardrails.md#how-levels-combine).

## Filters and routers

- A **filter** reads a request before it is sent on. It can remove things,
  such as passwords or customer names, or stop the request. See
  [Filters](../manage/filters.md).
- A **router** is something a tool can call instead of a model. It picks the
  model for each request, for example by size or by what the request is
  about. See [Routers](../manage/routers.md).

## What happens to a request

Every request goes through the same steps:

1. The gateway finds out whose key it is, and which project and organisation
   it belongs to.
2. It checks the guardrails: may this key use this model, and is there budget
   and rate limit left?
3. It runs the filters, which can remove secrets or stop the request.
4. It sends the request to the model, streams the answer back and records the
   cost.

## Chat and agents

- [Keera Chat](../use/chat.md) is a chat in the browser for everyone in the
  organisation.
- [Keera Agents](../use/agents.md) runs **agents**: assistants with their own
  machine that people give work in a chat, on a **squad**'s board or on a
  schedule. A [workspace](../use/workspaces.md) is a machine of your own with
  a coding agent.
- A [connector](../manage/connectors.md) holds the organisation's
  credentials for a service, such as Slack or GitHub, so agents can reach it.

Keera Chat and Keera Agents send every model call through the gateway with a
key in a person's name, so the same guardrails, filters and logs apply.

## Roles

- A **member**, usually a developer, uses their own keys and sees their own
  requests and sessions.
- An **administrator** runs one organisation.

See [Users and roles](../manage/users.md#roles).

## What Keera records

Every request is written to the **request log**: who sent it, which model
answered, how many tokens it used, what it cost, how long it took, and whether
it worked. The requests a coding agent sends for one instruction, or an agent
sends for one task, are grouped into a **session**.

**Keera never stores prompts or answers.** Only counts, costs and outcomes are
kept.

Every change an administrator makes is written to the **audit log**.
