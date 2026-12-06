# Users and roles

## Roles

| Role              | What they can do                                                                                                                                                                                                                                    |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Member**        | Use, rotate and revoke their own keys. See the organisation's usage, and their own sessions, requests and live map. Read the organisation's models, filters, routers and MCP servers. Create their own agents and workspaces, and work with squads. |
| **Administrator** | Everything in the organisation: people, projects, keys, models, guardrails, filters, routers, MCP servers, connectors and billing. Change every agent, and see every workspace.                                                                     |

## Add a person

Open **Users** and click **Add user**, or run:

```sh
keera user add ada@example.ch --role admin
```

![The users screen](../assets/images/users.webp){ .screenshot }

The row you added is an invitation. When they first sign in with that
address, they accept it with **Join**.

For someone who cannot use any of the sign-in buttons, choose **Signs in
with: A passkey**, or add `--passkey`. You get a set-up link that works once,
for 24 hours. Send it to the person privately. The address must be at your
organisation's email domain, if it has one. Only Keera can add a passkey
account at another domain.

```sh
keera user add ben@example.ch --passkey
keera user passkey-link ben@example.ch   # a new link, for a lost device
```

## Change a role

```sh
keera user role ada@example.ch admin
```

Or click the pencil next to their role on the **Users** screen. The person is
signed out of this organisation, so the new role applies at once.

## When someone leaves

Disable them:

```sh
keera user disable ada@example.ch
```

Or click **Disable** on the **Users** screen. At once:

- they cannot sign in, and all their sign-ins end
- every key that belongs to them is revoked for good, their agents' keys too
- their passkeys are deleted
- their [agents](../use/agents.md) stop within ten minutes; an administrator
  can take them over

Disabled people are hidden from the **Users** screen and from
`keera user list`; add `--all` to see them. Their usage and audit entries keep
their name. `keera user enable` lets them back in, without their old keys.
Someone who signs in with a passkey also needs a new
[set-up link](#add-a-person).
