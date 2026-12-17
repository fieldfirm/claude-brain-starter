# Claude Brain Starter

A free starter that gives Claude Code a long-term memory on a Mac: one folder of plain Markdown notes, plus one short rules file that Claude Code loads at the start of every session, in every project.

By Field Firm. MIT licence. Not made by, affiliated with or endorsed by Anthropic.

## Why

Each Claude Code session begins with a fresh context window. Claude Code reads a personal instructions file, `~/.claude/CLAUDE.md`, in every project. This starter adds one line to that file that imports a rules file from your brain folder, and one setting that lets Claude read the brain from any folder you start in. The rules tell Claude to search the brain before answering about past work and to save decisions where they belong.

## What is in it

- `Brain/` — the brain folder you copy to your home folder (`~/Brain`): a home page, a to-do list, a daily log and a people hub.
- `Brain/Rules/Claude-rules.md` — the one rules file. Read it before you install: it is all Claude is told.

## Install (Mac, Terminal)

You need Claude Code and a Claude plan that includes it. Read each command before you run it; none of them deletes anything.

**1. Get the files.** With git:

```bash
git clone https://github.com/fieldfirm/claude-brain-starter.git ~/claude-brain-starter
```

Or download the ZIP from this page and unzip it into your home folder as `claude-brain-starter`.

**2. Copy the brain into your home folder.** This stops if you already have a `~/Brain`:

```bash
if [ -e ~/Brain ]; then echo "~/Brain already exists. Nothing copied."; else cp -R ~/claude-brain-starter/Brain ~/Brain && echo "Copied to ~/Brain"; fi
```

**3. Add the import line to your personal instructions file.** This creates `~/.claude/CLAUDE.md` if it does not exist and adds one line at the end; nothing already in it changes:

```bash
mkdir -p ~/.claude && printf '\n@%s/Brain/Rules/Claude-rules.md\n' "$HOME" >> ~/.claude/CLAUDE.md && tail -n 1 ~/.claude/CLAUDE.md
```

The last line printed should be `@/Users/YOURNAME/Brain/Rules/Claude-rules.md` with your Mac user name. If your user name has a space in it, open the file and put a backslash before each space in that line; Claude Code does not import a path wrapped in quotes.

**4. Let Claude read the brain from any folder.** If you have no `~/.claude/settings.json` yet, this creates it:

```bash
if [ -e ~/.claude/settings.json ]; then echo "settings.json exists: edit it by hand (see below)."; else printf '{\n  "permissions": {\n    "additionalDirectories": ["%s/Brain"]\n  }\n}\n' "$HOME" > ~/.claude/settings.json && cat ~/.claude/settings.json; fi
```

If the file already exists, open it (`open -e ~/.claude/settings.json`) and add your brain's full path to `additionalDirectories` inside the `permissions` block (create either if missing). Settings files are strict JSON: no comments, no trailing commas. Run `echo $HOME/Brain` to see the path to paste.

**5. Check it loaded.** Start a new session in any folder (`claude` in Terminal) and:

- Say `hi`. The reply should start with `Brain: on`. That line is only in the rules file, so seeing it means the import loaded.
- Run `/context all` and check that `~/.claude/CLAUDE.md` is listed under Memory files.
- Run `/status` and check that `User settings` is in the Setting sources line.
- Ask: `what is on my to-do list?` Claude should read `~/Brain/To-Do.md` without asking for permission to read it.

If `Brain: on` is missing, run `tail -n 3 ~/.claude/CLAUDE.md` and check the import line's path matches `echo $HOME/Brain/Rules/Claude-rules.md` exactly.

## Use it

- `save this` — Claude files the decision or fact in the note where it belongs, editing what is there.
- `what did I decide about X?` — Claude searches the brain and names the notes it used.
- `add to my list: X` — a new box in `To-Do.md`.

## Limits

- The rules are instructions Claude reads, not locks; Claude may not follow them every time. The check line shows you when they did not load at all.
- Claude may ask before it edits a note: editing follows your permission mode.
- Notes Claude reads during a session are part of what is sent to Anthropic with that conversation. Do not put passwords, keys or card numbers in the brain.
- Written for macOS only.

## Licence

MIT. See `LICENSE`.
