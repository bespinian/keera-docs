# Guardrails

A guardrail says what an organisation, a project or a key may do. Set the
broad rules on the organisation, and narrow them for each project or key.

## What a guardrail holds

| Part              | What it does                                                                                                                               |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Models**        | The models and routers that may be called, by name or [by location](#models-by-location). Not set means "whatever the level above allows". |
| **Budgets**       | The most money to spend per day or per month, in CHF.                                                                                      |
| **Rate limits**   | The most requests or tokens per minute, day or month.                                                                                      |
| **System prompt** | An instruction put in front of every chat request.                                                                                         |
| **Filters**       | [Filters](filters.md) that run on every request.                                                                                           |
| **MCP tools**     | The [MCP](mcp.md) servers and tools that may be called.                                                                                    |

A level may have several budgets and rate limits, one per period. For example
a budget per day next to one per month. Each must hold.

## How levels combine

**A level can narrow what it inherits, but never widen it.**

- Model and tool lists must agree on every level. If the organisation allows
  `keera-speed` and `keera-frontier`, a project can allow just `keera-speed`,
  but not a third model.
- Budgets and rate limits are counted per level, and all of them apply. An
  organisation budget of CHF 10,000 and a project budget of CHF 1,000 are two
  limits.
- System prompts and filters add up, organisation first. A project keeps the
  organisation's and may add its own.

## Models by location

Instead of naming models, you can allow every model that runs in some places,
such as Switzerland (`ch`), the European Union (`eu`) or the gateway's private
network (`onprem`). The **Models** screen shows where each model runs. A place
matches only itself: `eu` does not include `ch`. A model with no location is
allowed by none.

In the panel, add a **Models** block and choose **By location**, or **By name
and location** to allow only some models in those places. On the command
line:

```sh
keera guardrail set project "Payments Platform" --locations ch,onprem
```

A model added later is allowed or not by where it runs. The limit also holds
for everything else that reads your prompts:

- A [router](routers.md) is allowed only when every model it may send to, or
  decide with, runs in those places.
- A [filter](filters.md) that runs somewhere else stops the request with
  `403 location_not_allowed`, rather than send it there. Keera refuses to
  save such a guardrail.

## Set a guardrail in the panel

On **Projects**, click **Guardrails** on a project, or **Organisation
guardrails** at the top. On **API keys**, click **Guardrails** on a key. Each
part is a block in the dialog: add the ones you need.

![The guardrails dialog](../assets/images/guardrails.webp){ .screenshot }

## Set a guardrail on the command line

```sh
# A project may use two models, 120 requests a minute and CHF 500 a month
keera guardrail set project "Payments Platform" \
  --models keera-speed,keera-frontier --requests 120 --budget 500 --period month

# One key may also spend no more than CHF 5 a day
keera budget key "Ada's laptop" --budget 5 --period day

# Once the project's monthly budget is spent, slow it down instead of stopping it
keera budget project "Payments Platform" --throttle-requests 5 --throttle-tokens 50000

# A standing instruction for the whole organisation
keera guardrail set org --system-prompt "Answer in English. Never output customer data."
```

`keera limit` and `keera budget` set one part each. With no flags, they show
what is in force.

## See what applies

Before you change a limit, check what is in force now:

```sh
keera guardrail effective key "Ada's laptop"
```

This shows the combined result, and which level decided each value.
Developers see the same on [My access](../use/my-access.md).

## Budgets and rate limits in detail

- **Budgets** reset at midnight UTC (daily) or on the 1st of the month
  (monthly). A request over budget is refused with `402`, and the message says
  when the budget resets. To slow requests down instead, give the budget a
  [throttle](#slow-down-instead-of-stop).
- **Rate limits per minute** refill continuously. Per day or month, they reset
  like budgets. A request over the limit is refused with `429` and a
  `Retry-After` header.

## Slow down instead of stop

A budget can have a throttle: a few requests or tokens per minute that still
go through once the budget is spent. Developers keep working, only slower,
until the budget resets.

- Over the throttle, a request gets `429` with a `Retry-After` header. Agents
  wait and retry on their own.
- Spend goes past the budget, as fast as the throttle allows. A throttle in
  tokens limits the extra spend better than one in requests, since one request
  can carry a very long prompt.
- Every other budget must still hold. If the project's budget throttles but
  the organisation's does not, a spent organisation budget still stops the
  request.
- Prepaid [credit](billing.md) never throttles. When it is used up, requests
  stop.

In the panel, set it in the budget's block of the guardrails dialog. On the
command line, `--throttle-requests` and `--throttle-tokens` change the throttle
of the budget `--period` names. Set both to `0` to stop requests again once the
budget is spent.
