# Skills

A **skill** is instructions for one kind of work, such as writing offers.
Give it to [agents](agents.md) and [workspaces](workspaces.md). An agent sees
each skill's name and description, and reads the rest when a task needs it.

Skills belong to the organisation. Everyone in it sees them. Only a skill's
creator and administrators change or delete it.

## Create a skill

In Keera Agents, open **Skills** and click **Create skill**:

| Field            | What it means                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| **Name**         | Lowercase letters, digits and hyphens. Agents know the skill by it.                              |
| **Description**  | What it does and when to use it. Agents see only this until they need the skill, so be specific. |
| **Instructions** | What the agent does, step by step, in Markdown.                                                  |

A skill may also hold text files, such as a price list. Add them under
**Files** on the skill's page, and refer to them by their path in the
instructions.

Or click **Upload**, and choose a `SKILL.md` or a zip of a skill's folder,
up to 1 MiB. Skills use the [Agent Skills](https://agentskills.io) format, so
skills made for Claude, pi or Cline work. **Download** on a skill's page gives
you its folder as a zip.

**Upload new version** replaces the skill's name, description, instructions
and files.

## Give it to an agent

On an agent's or workspace's **Tools** tab, its owner or an administrator
clicks **Choose** beside **Skills**. An agent takes up to 50.

A changed skill reaches an agent at its next task. A workspace's coding agent
finds its skills in `~/.agents/skills`, within a few minutes of a change.

A skill's page lists who has it under **Given to**.
