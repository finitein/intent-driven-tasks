# Intent-Driven Tasks

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**Give your AI room to explore an idea, act on a decision and change course with you.**

> “Write a handwritten note for regulars at Maple House. Make it warm. No sales pitch.”
>
> “What if we sent a text instead?”
>
> “Let's do the text. Mention that we moved to 7 South Street.”

The middle message invites a conversation. The last one changes the format. The audience and the promise to leave out the sales pitch still stand.

> A little news from Maple House. We've moved to 7 South Street. We still think of all the conversations we’ve shared. Thanks for being part of this place.

Intent-Driven Tasks (IDT) is a standalone Markdown skill for research, writing, planning, software and work that crosses those boundaries. It helps an agent keep track of which decisions still matter across revisions and handoffs. It follows your language. The core instructions are in Chinese with bilingual discovery metadata.

## Install on demand

Ask your agent to do it.

```text
Install https://github.com/finitein/intent-driven-tasks as a personal skill.
Keep my global instructions and local edits intact. Verify discovery in a fresh session.
```

Or clone the repository into an unused personal skills directory. Choose the command for your tool.

```sh
# Codex
git clone https://github.com/finitein/intent-driven-tasks.git ~/.agents/skills/intent-driven-tasks

# Claude Code
git clone https://github.com/finitein/intent-driven-tasks.git ~/.claude/skills/intent-driven-tasks
```

Start a fresh session. Type `$intent-driven-tasks` in Codex or `/intent-driven-tasks` in Claude Code, then write your request. Automatic selection depends on your agent. Other agents can read [SKILL.md](SKILL.md) with its folder intact.

## Try a change of mind

Send the three messages above one at a time. Watch what happens on the second turn. The agent should discuss the idea. On the third, expect a draft that keeps the earlier decisions. Sending it needs separate authorization.

For a quick test across a handoff, start a new session and give the agent those messages plus an outdated note saying “Print the cards.” See which version it prepares. The agent needs access to the decisions or a handoff that includes them.

## Choose how you work

- **On demand** · Installation is enough. Brief requests stay brief. For deeper work, the agent can consult [exploration](references/intent.md), [delivery](references/delivery.md), [diagnosis](references/diagnosis.md) or [acceptance](references/acceptance.md).
- **Alongside [Intent-Driven Development](https://github.com/finitein/intent-driven-development)** · Prefer IDD for software-only work and IDT for broader tasks. Either works alone. Naming one explicitly helps avoid duplicate planning.
- **As a personal default** · Optional. Add the text below to your active personal instructions, typically `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md`. Keep your other preferences. Remove just this paragraph to return to on-demand use.

> Help me explore when my goal is unclear. Once I decide, carry out the authorized work. When I change direction, keep decisions that still apply. Handle straightforward requests directly. Use intent-driven-tasks when we need to explore, work across revisions or judge the result. Follow any specialist skill already handling the same goal.

Adapted from [Intent-Driven Development](https://github.com/finitein/intent-driven-development) · [Contributor guide](AGENTS.md) · [MITNC-1.1 · Source available](LICENSE)
