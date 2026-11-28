# Get started

Keera Gateway runs at <https://gateway.keera.ch>, in a Swiss cloud. Your
tools, Keera Chat and Keera Agents send their requests there with a key, and
the gateway passes them on to a model.

```mermaid
flowchart LR
  tools["Your tools<br>Claude Code, Codex,<br>apps, notebooks"] -->|HTTPS + API key| gw
  apps["Keera Chat<br>Keera Agents"] --> gw
  gw["Keera Gateway"] --> local["Open models<br>Keera Engine"]
  gw --> hosted["Hosted models<br>Anthropic, OpenAI, Google,<br>Mistral, Swiss providers"]
```

- Follow the [Quickstart](quickstart.md) to send a first request.
- Read [Key concepts](concepts.md) to see how the parts fit together.
