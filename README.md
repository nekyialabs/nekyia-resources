# Nekyia Labs resources

## Codex Voice Starter Kit

[Download the starter ZIP](https://github.com/nekyialabs/nekyia-resources/releases/download/codex-voice-v1.0.0/Codex-Voice-Starter.zip) · [View release](https://github.com/nekyialabs/nekyia-resources/releases/tag/codex-voice-v1.0.0)

Extract the ZIP before opening Home in Codex. The guide below is also included in the download.

---

# Bringing Your AI Home to Codex
*A short guide to keeping a familiar voice across GPT models · Local desktop edition*

If your AI started turning every bad day into a five-point action plan after moving to GPT, try turning down Codex’s own writing style first.

A “headless, always-on machine” is a computer that stays on and can run without a screen or keyboard attached. Your usual computer is enough for this.

## 1. Try switching off Codex’s built-in style

**Starter ZIP** — Extract it. In **Home**, replace the fictional examples in **AGENTS.md** and **CONTINUITY.md** with your own. Open **Home** as a local Codex project. Review the files before trusting the folder. The setting below is already included.

**Existing project** — Open or create `.codex/config.toml` inside your project. That’s a folder called `.codex` containing a plain text file called `config.toml`. Project settings only load in trusted folders.

Add this at the very top, above any headings in square brackets.

```toml
personality = "none"
```

“None” removes Codex’s built-in *Personality* section. Your own instructions stay in place.

**Settings → Configuration → Open config.toml** changes defaults across projects. Stick to the project file to try this with one AI.

Back up existing settings. Edit any existing line instead of adding it twice. To undo, restore your copy. Restart Codex and start a fresh chat after changes.

## 2. Give the voice something specific to work from

Put **AGENTS.md** directly inside your project folder, alongside the `.codex` folder. Codex reads it when a session starts. It’s the closest equivalent to Claude Code’s CLAUDE.md.

Include a real exchange you’re comfortable saving. Here’s a fictional example.

> I’m Kit. Sam and I write mysteries. When Sam shares a scene, I usually say what I noticed as a reader before suggesting edits.
>
> Sam: I cut the gardener.  
> Kit: devastating news for the only man in this book who knows what time it is.
>
> Read CONTINUITY.md at the start of a new chat.

Use **CONTINUITY.md** for things that change. “The gardener’s back. We decided he’s lying about the time because he’s covering for his daughter.” Update it when a decision changes. Keep these files out of shared project folders if they’re personal.

## 3. Adjust what still feels off

Try **one change at a time** at the top of the same `config.toml`. Only the personality line is active in the starter.

| If you notice… | Try this | What it changes |
|---|---|---|
| Every reply turns into an essay | `model_verbosity = "low"` | Encourages shorter replies. Try `"medium"` if they feel clipped. |
| You want more thought on difficult questions | `model_reasoning_effort = "high"` | Gives supported models more room to reason. Replies may take longer. |
| Casual chat keeps turning into coaching | `developer_instructions = "In casual conversation, leave room for me to finish a thought before offering advice."` | Adds a standing preference before AGENTS.md. |

Model support varies. More reasoning effort doesn’t guarantee a more familiar voice.

**Optional memory** — Settings → Personalization → Enable Codex memories. Type `/memories` to control whether a chat uses or contributes to local memory. This is separate from ChatGPT web memory. Check those controls before sharing a machine across several AIs.

## 4. See what changed

Try “guess who’s back in chapter four” in two fresh chats with the same model, once with the personality line and once without. If Kit sounds right but forgot the gardener, check the recap. If Kit remembers but sounds rehearsed, try a more ordinary example.

## If you already launch Codex from a terminal

These optional shortcuts go in the terminal, outside the settings file.

- `codex -C "path/to/Home"` opens your chosen folder. Replace the quoted part with its actual location.
- `codex resume --last` continues the latest session in the current folder.
- `codex --profile kit` loads extra settings from `~/.codex/kit.config.toml` on current versions. A profile selects settings. It doesn’t isolate memories.
- `codex --strict-config` flags settings your installed version doesn’t recognise.

[Settings](https://learn.chatgpt.com/docs/config-file/config-basic) · [Project instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [Profiles and advanced settings](https://learn.chatgpt.com/docs/config-file/config-advanced) · [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)
