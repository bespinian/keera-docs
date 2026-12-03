# Control keys

A control key lets your own application manage your organisation through
the control API, without anyone signing in. Use one for a script that adds
people, a tool that reads usage, or a system that provisions projects and
keys.

A control key belongs to the organisation, not to a person. It keeps
working when whoever created it leaves. It is not an
[API key](projects-and-keys.md#issue-a-key): it reaches the control API and
never the models.

## Create a key

Open **Control keys** under Administration and click **Create control key**.

| Field   | What it means                                                          |
| ------- | ---------------------------------------------------------------------- |
| Name    | The application that holds the key. The audit log names the key by it. |
| Role    | What the key may do. See [Roles](#roles).                              |
| Expires | 90 days by default. You can pick 30 days, 1 year, or never.            |

On the command line:

```sh
keera control-key create "billing sync" --role viewer
keera control-key create "provisioning" --role admin --expires never
```

**The secret is shown only once.** Keera stores only a hash of it.

Only an administrator creates, rotates, renames and revokes control keys,
and only while signed in. A control key cannot manage control keys.

## Roles

| Role                 | What it may do                                                                           |
| -------------------- | ---------------------------------------------------------------------------------------- |
| View only (`viewer`) | Read what an administrator reads: usage, requests, the audit log, people, keys.          |
| Member (`member`)    | What a [member](users.md) may do. It belongs to no person, so it sees no one's requests. |
| Admin (`admin`)      | What an administrator may do, in this organisation only.                                 |

A view-only key can only send `GET` requests. Anything else is refused with
the error code `read_only`.

Give each application its own key, with the smallest role that works.

## Use a key

Send the key in the `Authorization` header to the control API, under
`/control`:

```sh
curl https://gateway.keera.ch/control/v1/usage \
  -H "Authorization: Bearer $KEERA_CONTROL_KEY"
```

`GET /control/v1/me` tells you which key you sent and its role. Every route
is in the [API reference](../reference/api/index.md).

Changes a key makes show in the audit log as
`control key <name> (<id>)`.

## Rotate a key

Rotating replaces a key with a new one of the same name and role. The new
key lasts as long as the old one was given, counted from now. Click
**Rotate** on the key's row, or run:

```sh
keera control-key rotate "billing sync"
```

**The old key stops working at once.** To switch with no outage, create a
new key, put it in your application, then revoke the old one.

## Rename or revoke a key

Click the pencil on the key's row to rename it, or **Revoke** to stop it
working. On the command line:

```sh
keera control-key list            # --all adds revoked keys
keera control-key set "billing sync" --name "ledger sync"
keera control-key revoke "billing sync"
```

After a rename, new audit entries use the new name. Older entries keep the
old one, and the id stays the same.

The application holding a revoked key is refused from its next call. **Last
used** tells you whether anything still uses a key before you revoke it.
