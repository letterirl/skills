# Letter IRL agent skill

An [Agent Skills](https://agentskills.io) skill that teaches an AI agent to print and mail real
letters and postcards to US addresses with [Letter IRL](https://letterirl.com).

The agent writes the mail with the user and makes a free preview. The user checks the preview and
presses Send. The agent cannot send mail by itself.

The skill is in [`skills/letter-irl/SKILL.md`](skills/letter-irl/SKILL.md).

## You also need the Letter IRL connector

The skill tells the agent how to use Letter IRL's MCP server; it does not connect to it. Connect
your app first:

- **Server:** `https://api.letterirl.com/mcp` (Streamable HTTP, OAuth sign-in in your browser)
- **Instructions for each app** (Claude, ChatGPT, Codex, VS Code, Hermes and others):
  https://letterirl.com/connect

## Install the skill

**skills.sh** (Claude Code, Codex, Cursor and other agents it supports):

```sh
npx skills add letterirl/skills
```

**By hand:** copy the `skills/letter-irl` folder into your agent's skills folder. For Claude Code
that is `~/.claude/skills/letter-irl/` for every project, or `.claude/skills/letter-irl/` inside one
project.

## What it costs

Previews are free. Mailing is paid on Letter IRL's own checkout page, in the user's browser; no
tool takes card details. Current prices: https://api.letterirl.com/capabilities.json

## Support

- Questions about Letter IRL or your mail: support@letterirl.com
- Problems with the skill itself: open an issue in this repository

## Licence

[MIT No Attribution](LICENSE). Copy and adapt the skill freely.
