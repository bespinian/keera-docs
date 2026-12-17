# Routers

A router is something a tool calls instead of a model. The tool puts the
router's name in the `model` field, and the router picks a model for each
request.

Use a router to:

- send small tasks to a cheap private model and hard ones to a large hosted
  model
- let your app say which model a request needs
- fall back to another model when one is down or rate limited
- send a small share of requests to a new model, as a canary
- try a new model on real requests, unseen, before it answers anyone
- spread requests across several copies of a model
- redact only the requests that go to a hosted model
- switch to a private model once the hosted budget is spent

<iframe class="video" src="https://www.youtube-nocookie.com/embed/bQbtoC4KQpY" title="Keera Gateway - Routers" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe>

## The steps

A router is a tree of steps. A request enters on the left and ends at a model.

| Step              | What it does                                                                                                   |
| ----------------- | -------------------------------------------------------------------------------------------------------------- |
| **Route**         | picks one model from a list                                                                                    |
| **Filter**        | runs one of your [filters](filters.md)                                                                         |
| **Budget**        | counts what passes; over the budget, takes its "over limit" branch, or refuses with `402` if it has none       |
| **Rate limit**    | counts requests or tokens; over the limit, takes its "over limit" branch, or refuses with `429` if it has none |
| **System prompt** | adds an instruction to the requests that pass                                                                  |
| **Mirror**        | copies a share of requests to another model in the background; see [Mirror a model](#mirror-a-model)           |
| **Model**         | sends the request to one model                                                                                 |

![The router editor draws the steps as a tree.](../assets/images/router-editor.webp){ .screenshot }

This router, `guarded`, removes credentials, sends long requests to the hosted
model and short ones to the private model. On the way to the hosted model, it
also removes client names. Once CHF 50 are spent in a month, everything goes
to the private model.

## How a route step chooses

| Mode            | Picks by                                 | Extra cost           |
| --------------- | ---------------------------------------- | -------------------- |
| **Instruction** | a small model reads the request          | one short generation |
| **Size**        | how long the request is                  | none                 |
| **Header**      | a header the client sends                | none                 |
| **Fallback**    | the order of the list, until one answers | none                 |
| **Latency**     | which model answered fastest recently    | none                 |
| **Least busy**  | which model has the fewest open requests | none                 |
| **Weighted**    | a share for each model, such as 95 and 5 | none                 |

!!! note "A route step is no data boundary"

    An instruction step sometimes misjudges, and a header step does what the
    client says. To keep client data in, put a [filter](filters.md) on the
    hosted model's branch.

An instruction step reads each model's description, so
[write good descriptions](models.md#write-a-good-description) first. They
decide more than the instruction.

In the instruction, say which kind of request goes where, and which way to err:

```text title="route.txt"
Send small, simple requests to the cheapest model, such as a rename or a commit
message.

Send requests that need planning or reasoning to a more capable model.

If you are unsure, choose the more capable model.
```

Write rules like these. A single sentence or a question makes the model
choose worse.

### Route by header

A header step lets your app choose. It sends a header, such as
`X-Keera-Route: hard`, and the step sends the request to the model you gave
that value. The app names a value, not a model, so you can point `hard`
elsewhere without changing the app.

- A value is lowercase letters, digits and hyphens. Case and spaces in the
  header do not matter.
- Every model in the step needs a value, or must be the fallback.
- The header cannot be one that carries the key, such as `Authorization`.

The client decides, so use a budget to hold spend down. Coding agents send
the same headers on every request, so header steps suit your own apps best.

### Weighted, for a canary

A weighted step gives each model a weight and sends it that share of requests.
With `keera-speed` at 95 and `keera-speed-next` at 5, the new model gets 5%.
Raise its weight step by step while you
[watch the router](#check-and-watch-it).

- Weights are relative, from 0 to 1000. 95 and 5 is the same as 19 and 1.
- A model of weight 0 gets requests only when the others fail.
- A conversation stays on one model, so it keeps its prompt cache. Choose
  **Each API key stays on one model** to give the canary a fixed group of
  callers instead. An app with one key then goes all one way.
- Raising a weight only moves the conversations that need to move. The rest
  stay where they were.
- When a model fails, its requests go to the others, like a fallback step.

### When a model fails

Fallback, latency, least-busy, size and weighted steps try the next model when
one fails, so the client never sees it. A model fails when it cannot be reached,
answers with a `5xx`, or says it is rate limited with `429`. A rate-limited
model goes last until its `Retry-After` has passed, for at most five minutes.
A model that only refuses the request, such as with `400`, is not tried again
elsewhere: the next model would refuse it too.

A model can also take only so many requests at once; see
[Requests at once](models.md#requests-at-once). One more goes to the next
model in the step.

## Create a router

In the panel, open **Routers** and click **Create router**. Give it an alias,
and optionally a display name and description. Then click a step to change it,
or a **+** on a line to add a step there.

On the command line, a router with one route step:

```sh
# Let a small model decide
keera router add auto --model keera-speed \
  --destinations keera-speed,keera-frontier --fallback keera-speed \
  --prompt @route.txt --display-name Auto

# By size: up to 4,000 tokens to the private model, the rest to the hosted one
keera router add bysize --mode size --destinations keera-speed:4k,keera-frontier

# Fallback: the private model first, the hosted one when it is down
keera router add ha --mode fallback --destinations keera-speed,keera-frontier

# By header: the app sends X-Keera-Route: cheap or hard
keera router add byapp --mode header --header X-Keera-Route \
  --values cheap=keera-speed,hard=keera-frontier --fallback keera-speed

# Weighted: 5% to the new model, each conversation kept on one
keera router add next --mode weighted \
  --destinations keera-speed:95,keera-speed-next:5
```

To move the canary on, change the weights with `keera router set next
--destinations keera-speed:75,keera-speed-next:25`.

For a whole tree, write the steps as JSON and use `--file`. `keera router show
<alias> --json` prints a router in that format, so you can edit it and save it
with `keera router set`.

## Mirror a model

A mirror step copies a share of the requests that pass it to another model.
The request goes on to its own model as before, and the client gets only that
model's answer. Use it to see how a new model would do on real requests before
it answers anyone.

- The share is from 1 to 100%. A conversation is copied whole or not at all.
- The copy is the request as the answering model gets it, after every filter
  before the mirror step. Put the mirror step after the filters that keep
  data in.
- The copy is paid for and counts against the router's and key's budgets. It
  does not count against rate limits.
- Each copy is its own row in the request log, marked **Mirror**, with the
  same request id as the request it copies. The log can leave copies out, or
  show only them; see [Requests](../monitor/requests-and-sessions.md#requests).
- A request passes at most two mirror steps.

The router's screen lists the copies apart, with how many failed.

## When it cannot decide

An instruction step may fail to decide, for example when its model is down. A
header step cannot decide when the header is missing or has an unknown value.
Choose what happens when you create the step:

- `--fallback <model>` sends the request there. Good when the goal is saving
  money.
- `--no-fallback` refuses the request. Good when no prompt should reach the
  hosted model by default. A header step's refusal lists the values the
  client may send.

## Allow the router

A key may call a router only if its guardrail allows it, like a model.
Allowing a router allows every model it can send to. To send all of a
project's traffic through a router, allow only the router:

```sh
keera guardrail set project "Payments Platform" --models guarded
```

The key's own guardrails still apply around the router. A router can never
loosen them.

## Check and watch it

**Check**, or `keera router check <alias>`, sends sample prompts through each
instruction step and shows where each went, and how sure the deciding model
was. For the other route steps, it checks that each model answers. For a header
step, it also shows which values go to each model, and for a weighted step each
model's share.

When a real prompt went to the wrong model, click **Try** on the router's
screen, or run `keera router try <alias> <prompt>...`. It works like a
[filter's try](filters.md#check-and-try), and also shows each model's
share of the vote, so a close call shows as one.

Mistakes in routing are quiet: every request still gets an answer. So watch
the router's screen. It shows how requests were split between models, how
often it fell back, how often each failed, and what deciding added to the
wait. It also shows how
much of each budget, and of each rate limit per day or month, is used. On the
command line, run `keera router report <alias>`.

A tool sees where its request went in the
[`X-Keera-Router` header](../use/api.md#headers-you-get-back).
