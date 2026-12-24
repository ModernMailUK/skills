# ModernMail skills

Agent skills for [ModernMail](https://modernmail.co.uk), a UK service that prints a document, puts it in an envelope and posts it. Royal Mail delivers it.

## modernmail-letters

Teaches an AI agent to send a real paper letter: upload a PDF or Word document, check the address, get a quote, confirm with you, place the order, then track or cancel it. The agent always shows you the price and waits for your yes before it orders.

In Claude Code the plugin also adds the command `/modernmail-letters:send-letter`.

The skill follows the open [Agent Skills](https://agentskills.io) format, so it works in any agent that reads `SKILL.md` files.

### Install in Claude Code

```
claude plugin marketplace add modernmailuk/skills
claude plugin install modernmail-letters@modernmail
```

### Install anywhere else

Copy the folder `plugins/modernmail-letters/skills/modernmail-letters` into your agent's skills folder (for Claude Code, `~/.claude/skills/`). The same file is served at <https://modernmail.co.uk/skills/modernmail-letters/SKILL.md>.

### Give it a key

1. Create a free account at <https://modernmail.co.uk/register?for=developers>.
2. In Account → Apps, create a key. Choose **Sandbox** to try it without posting or paying for anything.
3. Set the key as the `MODERNMAIL_API_KEY` environment variable where your agent runs. Do not paste it into a chat.

If your agent already has the ModernMail MCP server connected, the skill uses those tools and needs no key of its own.

### What keeps spending safe

- Orders are paid from credit you add on the website. The agent cannot add credit or see a card.
- Every key has a daily spending limit that you choose.
- The skill tells the agent to quote first and wait for your yes. That is an instruction to the agent; the daily limit and your balance are what ModernMail enforces.

### Reference

- [How it works for AI agents](https://modernmail.co.uk/ai-agents)
- [REST API](https://modernmail.co.uk/api) and [MCP server](https://modernmail.co.uk/mcp)
- Questions: <https://modernmail.co.uk/contact>

This repository is a published copy; issues are not monitored. MIT licence.
