# Installing Typer's guides in your assistant

Nothing here is required. Every guide is always one `get_guide` call away, and safety never depends on a copy. A copy only saves those calls.

## When to offer it

- Only where you can run the install yourself (you have a shell), or when the owner asks how.
- At most once per chat, and only after you had to call `get_guide` because no current copy was there.
- Never where this connector's own skills are already listed (names like `typer:typer-goals`): a second copy lists every guide twice.
- Write files only after the owner says yes in this chat.
- A copy that names an older version is simply ignored: read with `get_guide`, and do not remind the owner every chat.

## The plugin: Claude Code and Codex

One install brings both the Typer connection and these guides, and the assistant's plugin manager keeps the copy up to date. Where Typer was already connected by hand as `typer`, Claude Code and Codex each showed one Typer server after the install, not two.

- **Claude Code**, from a shell (inside a session, type each command with `/plugin` in place of `claude plugin`):

```
claude plugin marketplace add ShortCut2004/typer-plugin && claude plugin install typer-ai@typer-ai
```

- **Codex**, then a new session:

```
codex plugin marketplace add ShortCut2004/typer-plugin && codex plugin add typer-ai@typer-ai
```

- **Grok Build and Cursor** (not yet tried with a real install): Typer AI from their plugin marketplace once it is listed; until then the skill folder below.

## The skill folder: every other assistant

The download is one skill folder, `typer`, at https://mcp.dmtyper.ai/skill (a zip; it holds no account data).

- **Claude Code** without the plugin (when it does not list this connector's skills, e.g. a headless run or an older version): run this, then start a new session. Skip it when the owner uploaded the skill on claude.ai: that copy is synced already.

```
mkdir -p ~/.claude/skills && curl -fsSL https://mcp.dmtyper.ai/skill -o "${TMPDIR:-/tmp}/typer.zip" && unzip -oq "${TMPDIR:-/tmp}/typer.zip" -d ~/.claude/skills/
```

- **Codex** without the plugin (CLI or IDE): the same into the agents folder, then a new session. Codex finds a skill by its name, `typer`.

```
mkdir -p ~/.agents/skills && curl -fsSL https://mcp.dmtyper.ai/skill -o "${TMPDIR:-/tmp}/typer.zip" && unzip -oq "${TMPDIR:-/tmp}/typer.zip" -d ~/.agents/skills/
```

- **Cursor / Grok Build, VS Code Copilot, Gemini CLI** (not yet tried with a real install): the Codex command.
- **Claude apps** (claude.ai, Desktop, mobile): open the link above, then Customize, Skills, Add, Upload skill. Code execution and file creation must be on; on a Team or Enterprise plan the organisation owner turns Skills on first. Skip it when the web app already lists this connector's skills.
- **ChatGPT desktop** on a Business, Enterprise or Edu plan (not yet tried with a real install): Plugins, Skills, Add, Upload from your computer. The upload may show Needs Review.
- **ChatGPT web or mobile, and any other assistant**: nothing to install; `get_guide` covers it.

## Updating

The plugin updates through the assistant's plugin manager. For the skill folder, the same steps again: the unzip overwrites the old copy; on the Claude apps, upload again. The copy's "This copy" section names its version, and the server names the current one.
