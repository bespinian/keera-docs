# Models

Every model belongs to one organisation. A new organisation starts with a set
of models, such as `keera-speed`.

![The models screen](../assets/images/models.webp){ .screenshot }

## The alias

Tools call a model by its
[alias](../get-started/concepts.md#models-and-aliases), such as
`keera-speed`. An alias uses lowercase letters, digits and hyphens, up to 64
characters. It may also hold a slash, as in `anthropic/claude-sonnet`. A
hyphen cannot start or end the alias, or a part between slashes.

## Add a hosted model

Open **Models** and click **Add model**. The **model catalogue** lists every
model the built-in providers offer: Anthropic, OpenAI, Google, DeepSeek,
Mistral, Hetzner, PeakPrivacy, and the Swiss providers Infomaniak, stepping
stone, Phoeniqs and CSCS. It shows each model's context window, location and
list prices. Narrow it by location first: that is where prompts go.

![The model catalogue](../assets/images/catalogue.webp){ .screenshot }

1. Click a model.
2. Enter the alias.
3. Click **Add model**.

The catalogue also has embedding, rerank, transcription and decision models;
filter by **Kinds**. OpenAI's GPT-6 Luna is in it twice: as a chat model and
as a decision model.

The model uses the gateway's keys; see [Billing](billing.md).

On the command line, `keera model catalogue` lists everything the providers
offer, and this adds one:

```sh
keera model add keera-frontier --provider anthropic --backend-model claude-opus-5-5
```

For a model the catalogue lists under two kinds, the command adds the first
one listed. Add `--kind` for the other:

```sh
keera model add keera-luna-decides --provider openai --backend-model gpt-6-luna --kind decision
```

!!! warning "Prompts to a hosted model leave the gateway's private network"

    Every key may call a new model, unless a [guardrail](guardrails.md)
    limits its models. So before you add one, decide who may use it, and set
    a budget and a [filter](filters.md). The catalogue shows where each model
    sends prompts.

## Add your own model

For a model you run yourself, such as Keera Engine on vLLM, click
**Add self-hosted model**. Enter:

- the **alias** and a short **description**
- the **backend URL**, which the gateway must reach, such as
  `https://llm.example.ch/v1`
- the **backend model**: the name your server serves the model under (vLLM's
  `--served-model-name`)
- the **context window** in tokens
- under **Advanced options**, the **location**, such as `ch`, if the backend
  is on a public address. Keera needs it to apply
  [guardrails by location](guardrails.md#models-by-location).
- under **Advanced options**, the [**kind**](#model-kinds), if it is not a
  chat model

You set no prices. Your own model costs only the
[gateway fee](billing.md#the-gateway-fee).

```sh
keera model add my-coder --backend https://llm.example.ch/v1 \
  --backend-model qwen2.5-coder --max-context-tokens 32768 --location ch
```

### Requests at once

A server of your own slows down for everyone when it gets too many requests.
Set **Requests at once**, or `--max-in-flight`, to the most it should work on.
A request over that goes to the next model of a
[router's route step](routers.md#when-a-model-fails). Called directly, or when
no other model can take it, it is refused with `503` and `model_busy`, and
the client may retry after a second.

Each gateway replica counts on its own. With three replicas and a cap of 8,
the server can get up to 24 requests at once. 0 is no cap.

```sh
keera model set my-coder --max-in-flight 8
```

## Model kinds

| Kind              | What it does                                                                                                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Chat**          | Answers messages. The default.                                                                                                                                                                  |
| **Completion**    | Continues a text, for code completion.                                                                                                                                                          |
| **Embedding**     | Turns text into vectors, for search.                                                                                                                                                            |
| **Rerank**        | Ranks documents against a query.                                                                                                                                                                |
| **Transcription** | Turns audio into text. A hosted one may be priced per minute of audio.                                                                                                                          |
| **Decision**      | Decides, but writes no text, such as Keera Decider. Clients call it on [the Decisions API](../use/api.md); [gate filters](filters.md) and instruction [route steps](routers.md) decide with it. |

[The API](../use/api.md) says which endpoint takes which kind.

## Capabilities

A chat model can say what it does beyond text:

- **Tool calling:** the model calls tools. Coding agents need it.
- **Vision:** the model reads images, and so does a
  [gate](filters.md#what-a-gate-reads) on it. Set it only if the backend takes
  images: otherwise requests with images fail.
- **Reasoning effort:** the model takes `reasoning_effort`. People can then
  choose low, medium or high effort in [Keera Chat](../use/chat.md). Set it
  only if the backend takes the field: otherwise those messages fail.

Models from the catalogue come with them set. For your own model, set them
under **Advanced options**, or with `--capabilities`.
[Check the model](#check-a-model) afterwards.

```sh
keera model set my-coder --capabilities tools,vision
```

## Write a good description

The description tells people what the model is for. [Routers](routers.md) also
read it to choose a model, so describe the requests it should get, not the
model:

```sh
keera model set keera-speed --description \
  "Short, simple requests: renames, syntax questions, commit messages and one-line edits."
```

## Check a model

Open the model and click **Check**, or run:

```sh
keera model check keera-speed
```

The check gives the model a tool and a question only the tool can answer. It
reports whether the model made a proper tool call, whether streaming works,
and whether the server answered as the right model. Coding agents need tool
calls to edit files, so run the check after every change to a model.

If the model has [Vision](#capabilities), the check also shows it a red square
and asks its colour. If it has Reasoning effort, the check asks it with a low
effort. It warns when a capability does not match what the model does.

## Stop using a model

- To stop one project or key from using it, leave it out of that
  [guardrail's](guardrails.md) model list.
- To stop the whole organisation, open the model and turn it off, or run
  `keera model disable <alias>`.
- To remove it, delete it, or run `keera model delete <alias>`. A filter or
  router that uses it blocks the delete until you change it. The confirmation
  lists them.

## Add models from a file

`keera model apply models.yaml` adds or updates every model a file declares.
`keera model validate models.yaml` checks the file first, without a gateway.

```yaml title="models.yaml"
models:
  - alias: my-coder
    backends: [https://llm.example.ch/v1]
    backend_model: qwen2.5-coder
    max_context_tokens: 32768
    max_in_flight: 8
    location: ch
    description: Short, simple requests, such as renames and one-line edits.

  - alias: keera-frontier
    provider: anthropic
    backend_model: claude-opus-5-5
    description: Design, architecture and multi-step reasoning.
```
