# session-handoff

[![Hermes Skill](https://img.shields.io/badge/Hermes-Skill-7c3aed?style=flat-square)](https://github.com/NousResearch/hermes-agent)
[![Category](https://img.shields.io/badge/category-productivity-0ea5e9?style=flat-square)](#install)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

> Wrap a Hermes chat into a disk-verified handoff file, then open the next window with a Roman-numeral title.

**Current skill version: v1.0.0**

This is a **Hermes Agent skill**. It is **not** the core slash `/handoff` (that command hands a live session to Telegram/Discord).

| You want | Use |
| --- | --- |
| Summarize this window, write `/tmp/...`, continue in a new chat | **`/session-handoff`** (this skill) |
| Move the live session onto a messenger | Core `/handoff` |

## Why this exists

Hermes Desktop chats die when the context window fills or you open a fresh window. The next agent then re-litigates decisions that were already made. `session-handoff` is the standard wrap: a short markdown brief on disk plus a three-line prompt you paste into the new chat.

The old local skill was named `handoff`. Hermes refused to bind `/handoff` because the core command already owns that slug. This package is the rename that actually wires a slash.

## Install (Hermes drop-in)

```bash
git clone https://github.com/Unix-Dev-Ops/session-handoff.git
mkdir -p ~/.hermes/skills/productivity
cp -a session-handoff/skills/productivity/session-handoff \
  ~/.hermes/skills/productivity/
```

In a Hermes session:

```text
/reload-skills
/session-handoff
```

Optional args are the **focus of the next session**, not a filename:

```text
/session-handoff finish enabling the showskills plugin
```

## What it produces

1. A markdown file under the OS temp dir (Linux/macOS: `/tmp/session-handoff-<slug>.md`).
2. A reply that reports the **absolute path** and **byte size**.
3. A fenced three-line prompt:

```text
Read the handoff file created for this chat window titled "<CurrentWindowTitle>":
<absolute path>
Name the next chat window "<CurrentWindowTitle> II"
```

Sequel titles use Roman numerals (`II`, `III`, `IV`), never Arabic `2`.

The agent cannot rename the next Desktop tab. You paste the prompt into a new window (or `/title` / `hermes sessions rename` in that session).

## Package layout

```text
skills/productivity/session-handoff/
  SKILL.md          # law the agent follows (this is the product)
README.md           # humans
LICENSE             # MIT
GITHUB-SETUP.md     # first push to Unix-Dev-Ops/session-handoff
CONTRIBUTING.md
```

Live path Hermes reads: `~/.hermes/skills/productivity/session-handoff/SKILL.md`  
Staging path on the author machine: `~/.hermes/hermes-skills-manager/local/session-handoff/`

## Standing rule (SOUL / AGENTS)

```text
Wrapping a chat for a new window: /session-handoff.
Do not use builtin /handoff for that (messenger transfer only).
```

## Related

| Project | Role |
| --- | --- |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | The agent this skill serves |
| [session-librarian](https://github.com/NousResearch/hermes-agent) (bundled) | Rename/archive sessions; no handoff file |

## Author

**Vituvo** ([@Unix-Dev-Ops](https://github.com/Unix-Dev-Ops))

## License

[MIT](LICENSE) - Copyright (c) 2026 Vituvo
