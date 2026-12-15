# Typer AI

Typer AI answers your leads on Instagram, Messenger and WhatsApp. This plugin connects your assistant to your
Typer account and brings Typer's guides with it, so the assistant knows how the bot behaves and the shortest
correct way to do each job.

With it you can ask, in your own words:

- how the bot is doing, which leads came in, and what a conversation said;
- to change what the bot asks and in what order, its answers, follow-ups, automations, rules and settings;
- what a lead would get right now (the bot is tested as a lead, nothing is sent).

Every change is shown to you first. Deleting, turning the bot off, going live and new links wait for your yes,
and most changes can be undone from the chat or in Typer.

## Install

You need a Typer account (https://dmtyper.ai). The first time a Typer tool runs, your assistant opens a Google
sign-in; use the Google account you use for Typer.

- **Claude Code**: `/plugin marketplace add ShortCut2004/typer-plugin`, then `/plugin install typer-ai@typer-ai`.
- **Codex**: `codex plugin marketplace add ShortCut2004/typer-plugin`, then install Typer AI from `/plugins`.
- **Grok Build and Cursor**: add this repository as a plugin marketplace, or install Typer AI from the
  marketplace once it is listed there.
- **Claude apps and ChatGPT**: add the Typer connector (`https://mcp.dmtyper.ai/mcp`); the guides come with it.

Already connected Typer by hand as `typer`? In Claude Code and Codex we saw one Typer server after the install,
not two. In another assistant, if every Typer tool shows twice, remove the connection you added by hand.

## What it contains

- `mcp.json`: one remote MCP server, `https://mcp.dmtyper.ai/mcp`. Sign-in is OAuth with your Google account;
  the plugin stores no key.
- `skills/typer`: Typer's guides, plain Markdown. Each copy names its version; when the server has a newer one,
  the assistant reads the current guide from the server instead.
- No hooks, no commands, no local code. The only network address is `mcp.dmtyper.ai`.

## Privacy and support

The plugin reads and changes only the Typer account you sign in to, and only what you ask for. Privacy policy:
https://dmtyper.ai/privacy. Terms: https://dmtyper.ai/terms. Questions: https://dmtyper.ai.
