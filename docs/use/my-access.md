# My access

**My access** is your own page in the panel. It shows each of your keys, and
for each one:

- the project it belongs to, when it was last used and when it expires
- this month's requests and spend
- how much of the budget is used, and when the budget resets
- the models it may call
- its [system prompt](../manage/guardrails.md#what-a-guardrail-holds), if any
- the filters that check its requests

Below the keys, it lists the requests that were refused or failed in the last
7 days, with the reason.

**Connect client** shows how to set up a tool with one of your keys; see
[Connect your tools](connect.md). **Open Keera Chat** opens
[Keera Chat](chat.md).

![My access shows your keys, your budget and why requests were refused.](../assets/images/my-access.webp){ .screenshot }

## Activate a key

An administrator can issue a key for you without seeing its secret. It shows
as **Not activated** until you activate it. Click **Activate** on My access,
and copy the secret: it is
[shown only once](../manage/projects-and-keys.md#issue-a-key). Or run:

```sh
keera key activate <key>   # its name or id
```

For Claude Code, let `keera connect claude-code` activate the key instead;
see [Connect your tools](connect.md#claude-code).

## Rotate or revoke a key

On the **API keys** screen, or with `keera key rotate` and `keera key revoke`.
My access also has **Revoke**.

- **Rotate** replaces a key with a new one in the same project, with the same
  guardrails and what it spent. The old key stops working at once. Do this
  when a key may have leaked. When you rotate a key, the new one expires when
  the old one would have, so only an administrator can renew an expired key.
  When an administrator rotates it, the new key gets the old one's full
  lifetime again, from now. An [agent's key](agents.md#stop-an-agent) cannot
  be rotated.
- **Revoke** stops a key for good.

Only administrators issue new keys. Ask yours when you need one.

## When a request is refused

Your tool shows the message the gateway sent, with a code.
[Errors](../reference/errors.md) says what each code means and what to do.
