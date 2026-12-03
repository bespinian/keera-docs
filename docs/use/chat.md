# Keera Chat

**Keera Chat** at <https://chat.keera.ch> is a chat in the browser, like
ChatGPT or Claude, for everyone in your organisation. Every message goes
through the gateway with one of your keys, under the
[same guardrails](../get-started/concepts.md#chat-and-agents) as any other
request.

<iframe class="video" src="https://www.youtube-nocookie.com/embed/P1jcDy8auR4" title="Keera Chat" allow="encrypted-media; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe>

![Keera Chat with a conversation open: the chats in the sidebar and a reply with a numbered list.](../assets/images/chat.webp){ .screenshot }

## Start a chat

1. Open Keera Chat and [sign in](sign-in.md#in-the-browser).
2. Pick a model at the top. You see only the chat models and routers your keys
   allow.
3. Type a message.

The **Chat** button on a model's page in the panel starts a chat with it.

If the model supports it, choose how hard it thinks with **Effort** in the
message box. Higher effort answers hard questions better, but takes longer and
costs more. **Default** leaves it to the model. Each chat keeps its effort.

If you have several keys, pick one under **Send with key** in the model menu.
You never need to copy a key's secret. A key that waits to be activated does
not show; [activate it on My access](my-access.md#activate-a-key) first. If you
have no usable key, Keera Chat tells you whom to ask.

## What you can do

- **Stop** a reply (or press Escape), **Answer again**, or **Edit** a message
  you sent.
- Attach images (PNG, JPEG, GIF or WebP), PDFs and text files with **+**, or
  paste or drop them. Every model reads text files, up to ten of 512 KiB each.
  Images need a model with [Vision](../manage/models.md#capabilities), up to
  ten a message.
- A PDF goes to a model with Vision as images of its pages, which count toward
  the ten. Any other model gets its text, so a scanned PDF needs Vision. If
  you switch to a model without Vision, earlier images are left out.
- Open a model's reasoning with **Show the thought process**, if it shares it.
- See how full the conversation is in the ring next to the send button. When
  it is full, start a new chat or pick a model that reads more.
- Set **Custom instructions** in the account menu. They are sent with every
  chat.
- Find old conversations by title with **Search chats** in the sidebar.
  **Pin**, **Rename**, **Export** or **Delete** one from its **More** menu.
  Pinned chats stay at the top.
- Start a new chat with Ctrl+Shift+O, or Cmd+Shift+O on a Mac.
- Pick a **Theme** in the account menu: System, Light or Dark.
- If you belong to [several organisations](sign-in.md#several-organisations),
  switch between them under **Organisation** in the account menu.
- Open the gateway's [My access](my-access.md) with **Keera Gateway**,
  [Keera Agents](agents.md) with **Keera Agents**, and these pages with
  **Help**, all in the account menu.

A model's reply is lost if you close the page while it is still being
written. The browser warns you first. An agent's reply is not lost: it shows
when you come back.

## Chat with an agent

Your [agents](agents.md) are under **Agents** in the model menu of a new chat.
You see the running ones you may give work to. The **Chat** button on an
agent's page in Keera Agents opens such a chat too.

- A chat stays with the agent it started with. You cannot edit a message or
  ask for another answer.
- An agent may take minutes to answer.
- Attach images, PDFs and files as for a model. Whether a PDF goes as page
  images or as text depends on the agent's model. The agent remembers them for
  the rest of the chat.
- **Stop** also cancels the agent's task.
- **Show the steps** shows what the agent did, and **Open in Keera Agents**
  opens the task.

## Budget and refusals

The account menu shows how much is spent of the tightest budget on your key:
its own, its project's or the organisation's. Click it to see your usage in
the gateway. If the gateway refuses a message, for example because a budget is
used up, the chat shows why. **Open in Keera Gateway** opens the request
there. See
[When a request is refused](my-access.md#when-a-request-is-refused).

## Your chats stay in your browser

Neither Keera Chat nor the gateway stores your conversations. They live in your
browser, separately for each person and organisation. An agent also keeps its
chats with you, as [tasks](agents.md#give-it-work). This means:

- **They do not move to another device or browser.** Use **Export chats** and
  **Import chats** in the account menu to take them along. The export file
  holds your chats, their attachments and your custom instructions, and is not
  encrypted. To share one chat, use **Export** in its **More** menu; that file
  holds no custom instructions.
- **Clearing the site's data deletes them.** A private window forgets them
  when it closes.
- **Signing out keeps them.** On a shared computer, use **Delete all chats**
  first. It keeps your custom instructions.

Importing keeps the chats already there, and replaces one only with a newer
copy of it. It takes the file's custom instructions only if you have none yet.

## Give someone access

_For administrators._ To let someone chat, issue a key in their name that
allows at least one chat model. See
[Projects and keys](../manage/projects-and-keys.md). Keera Chat creates no keys
itself.
