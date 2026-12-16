# The API

Keera Gateway speaks the APIs your tools already know. All of them live under
`/api` on the gateway's address, and all go through the same guardrails and
the same request log.

| API                     | Endpoint                             | Used by                        |
| ----------------------- | ------------------------------------ | ------------------------------ |
| OpenAI Chat Completions | `POST /api/v1/chat/completions`      | most tools and SDKs            |
| OpenAI Completions      | `POST /api/v1/completions`           | older tools, code completion   |
| OpenAI Embeddings       | `POST /api/v1/embeddings`            | search and retrieval           |
| Rerank                  | `POST /api/v1/rerank`                | search and retrieval           |
| Cohere Rerank           | `POST /api/v2/rerank`                | the Cohere SDK                 |
| Transcription           | `POST /api/v1/audio/transcriptions`  | speech to text                 |
| OpenAI Decisions        | `POST /api/v1/decisions`             | classifying and scoring        |
| Anthropic Messages      | `POST /api/v1/messages`              | Claude Code, the Anthropic SDK |
| Anthropic token count   | `POST /api/v1/messages/count_tokens` | Claude Code                    |
| OpenAI Responses        | `POST /api/v1/responses`             | Codex                          |
| Model list              | `GET /api/v1/models`                 | any of them                    |
| One model               | `GET /api/v1/models/<alias>`         | any of them                    |
| MCP servers             | `/api/mcp/<alias>`                   | MCP clients                    |

Put the name of a model or router in the `model` field. A chat model works
with Chat Completions, Messages and Responses: the gateway translates between
them. Every other kind works only with its own endpoint.

A transcription request is a form with the audio in `file`, as with OpenAI.
Filters read its `prompt`. It cannot stream.

```sh
curl https://gateway.keera.ch/api/v1/audio/transcriptions \
  -H "Authorization: Bearer $KEERA_API_KEY" \
  -F model=keera-whisper -F file=@meeting.mp3
```

A [decision model](../manage/models.md#model-kinds) takes OpenAI's Decisions
API, whatever its backend. OpenAI's own decision models get the request
unchanged. For every other model, images must be data URLs, and only `input`
may hold them. A decision cannot stream.

```sh
curl https://gateway.keera.ch/api/v1/decisions \
  -H "Authorization: Bearer $KEERA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "keera-decider",
    "input": "I was charged twice for my order.",
    "questions": [{
      "type": "choice", "name": "team",
      "instructions": "Which team should handle this?",
      "choices": [{"value": "billing"}, {"value": "technical"}]
    }]
  }'
```

Every endpoint and field is in the [API reference](../reference/api/index.md),
and every error code in [Errors](../reference/errors.md).

The panel and `keera` use a second API, the **control API**, under
`/control`. It is in the API reference too. To automate administration from
your own application, use a [control key](../manage/control-keys.md). From a
script, `keera` with `--json` also works; see the
[CLI](../reference/cli/index.md).

Keera Agents has no stable API yet: use `keera agent`, `keera task`,
`keera schedule` and `keera workspace`.

!!! note "The Responses API keeps no state"

    The gateway keeps no conversations, so the client sends the whole
    conversation each time. See
    [What Keera records](../get-started/concepts.md#what-keera-records).

## Authentication

Send your key in one of these headers:

- `Authorization: Bearer keera_sk_…`
- `x-api-key: keera_sk_…`
- `X-Keera-Key: keera_sk_…`

## Headers you can send

| Header                | What it does                                                                                                                                                                      |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `X-Keera-Session`     | groups requests into one [session](../monitor/requests-and-sessions.md#how-keera-finds-a-session); `X-Session-Id`, `Helicone-Session-Id` and `X-Claude-Code-Session-Id` also work |
| `X-Keera-Client`      | names your tool in the reports, instead of its `User-Agent`                                                                                                                       |
| `X-Request-Id`        | your own id for the request, kept if it is up to 64 simple characters                                                                                                             |
| `X-Client-Request-Id` | your own id, which you know even if no answer comes back                                                                                                                          |

## Headers you get back

| Header                           | What it tells you                                                                                                              |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `X-Keera-Model`                  | the model that answered                                                                                                        |
| `X-Keera-Router`                 | the router, and where it sent the request                                                                                      |
| `X-Keera-Filters`                | the filters that changed or checked the request                                                                                |
| `X-Keera-Budget-Scope`           | the level of the tightest budget: `org`, `project` or `key`                                                                    |
| `X-Keera-Budget-Limit`           | that budget, in CHF                                                                                                            |
| `X-Keera-Budget-Remaining`       | money left in it, in CHF                                                                                                       |
| `X-Keera-Budget-Reset`           | when it resets                                                                                                                 |
| `X-RateLimit-Limit-Requests`     | the tightest rate limit, in requests per minute                                                                                |
| `X-RateLimit-Remaining-Requests` | requests left this minute                                                                                                      |
| `X-Keera-RateLimit-Scope`        | the level of that limit                                                                                                        |
| `X-Keera-Removed-Tools`          | tools the provider runs itself, removed on the gateway's keys; see [Billing](../manage/billing.md#what-is-fixed-or-turned-off) |
| `X-Keera-Removed-Fields`         | fields that cost extra, removed on the gateway's keys; see [Billing](../manage/billing.md#what-is-fixed-or-turned-off)         |
| `X-Request-Id`                   | the request's id; search for it on the Requests screen                                                                         |
