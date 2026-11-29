# Sign in

## In the browser

Open <https://gateway.keera.ch>. The sign-in screen shows one button for each
way to sign in, such as Google.

Keera Chat and Keera Agents use the same sign-in. If you are signed in to the
panel, they do not ask again.

### Your first sign-in

The first time, you either create an organisation or join one:

- **Create organisation.** Give it a name. You become its administrator.
- **Join** your company's organisation, if an administrator added your
  address.

### Passkeys

If your administrator gave you a **passkey set-up link**, open it, give the
passkey a name and click **Add passkey**. Your device then asks for your
fingerprint, face or PIN. After that, sign in with **Sign in with a passkey**.

![Setting up a passkey from a set-up link](../assets/images/passkey-setup.webp){ .screenshot width="420" }

!!! tip "Add a passkey on each device"

    Once signed in with a passkey, open the **account menu**, with your name
    at the bottom of the sidebar, and choose **Your passkeys** to add one for
    another device.

### Several organisations

The organisation you work in shows under your name, at the bottom of the
sidebar. If you belong to more than one, or are invited to another, choose an
organisation in the account menu. Choosing one you are invited to accepts the
invitation. With many organisations, the menu lists the ones you used last,
and **Search organisations** finds the rest.

## In the terminal

Download `keera` for Linux, macOS or Windows from the
[releases page](https://github.com/bespinian/keera-gateway/releases), unpack
it and put it on your `PATH`. It signs you in through the browser:

```sh
keera login
```

A browser window opens. Sign in as usual, and the terminal is signed in too.
Where there are several ways to sign in, add `--provider`, such as
`--provider passkey`.

| Command                   | What it does                               |
| ------------------------- | ------------------------------------------ |
| `keera whoami`            | shows who you are signed in as, and where  |
| `keera logout`            | signs this machine out                     |
| `keera logout --all`      | ends all your sign-ins, on every machine   |
| `keera org list`          | lists your organisations                   |
| `keera org switch <name>` | makes commands act on another organisation |

A sign-in lasts 30 days, in the browser and in the terminal. Every command is
in [The keera CLI](../reference/cli/index.md).

!!! note "Working over SSH"

    `keera login` waits for the browser on the same machine. Over SSH, run
    `keera login --no-browser`, forward the port in the `cli_redirect` part of
    the address it prints with `ssh -L`, and open that address in your own
    browser. Or sign in on your own machine.
