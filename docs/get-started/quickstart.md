---
html_title: "Quickstart: send a first request through Keera Gateway"
---

# Quickstart

Use Keera on the public instance at <https://gateway.keera.ch> and send a
first request in five minutes.

<iframe class="video" src="https://www.youtube-nocookie.com/embed/iQ2n-lESx_o" title="Keera Gateway - Getting Started" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe>

## 1. Sign in

Open <https://gateway.keera.ch> and sign in.

![The sign-in screen](../assets/images/sign-in.webp){ .screenshot width="420" }

The first time, you
[create an organisation or join one](../use/sign-in.md#your-first-sign-in).
If you joined, your administrator adds credit and issues your key, so skip to
[step 5](#5-connect-claude-code).

**Getting started** shows what is left to do.

![Getting started shows a short checklist for a new organisation.](../assets/images/getting-started.webp){ .screenshot }

## 2. Issue a key

Open **API keys** and click **Issue key**. Give the key a name, such as
`my laptop`, and click **Issue key** in the dialog. Copy the secret now: it is
[shown only once](../manage/projects-and-keys.md#issue-a-key).

## 3. Add credit

A new organisation starts limited until its first payment. Open **Billing**
and click **Add credit**. See [Billing](../manage/billing.md) and the
[prices](https://keera.ch/en/pricing).

## 4. Send a request

Replace `keera_sk_…` with your key:

```sh
curl https://gateway.keera.ch/api/v1/chat/completions \
  -H "Authorization: Bearer keera_sk_…" \
  -H "Content-Type: application/json" \
  -d '{"model": "keera-speed", "messages": [{"role": "user", "content": "Hello"}]}'
```

`keera-speed` is one of the models a new organisation starts with.
[My access](../use/my-access.md) lists the ones you may use, and
[Models](../manage/models.md#add-a-hosted-model) explains how to add more.
Open **Requests** to see your request in the log.

You can also try a model in the browser, in the
[Playground](../use/playground.md).

## 5. Connect Claude Code

[Install `keera`](../use/sign-in.md#in-the-terminal), then:

```sh
keera login
keera connect claude-code
```

Run `claude` in your project. For other tools, see
[Connect your tools](../use/connect.md).

## Next steps

- [Key concepts](concepts.md): how organisations, projects, keys and
  guardrails fit together.
- [Manage your organisation](../manage/index.md): add people, projects and
  guardrails.
- [Keera Chat](../use/chat.md) and [Keera Agents](../use/agents.md): chat
  with models and give work to agents.
