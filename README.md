# session-handoff

[![Hermes Skill](https://img.shields.io/badge/Hermes-Skill-7c3aed?style=flat-square)](https://github.com/NousResearch/hermes-agent)
[![Category](https://img.shields.io/badge/category-productivity-0ea5e9?style=flat-square)](#install)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

**Version 1.0.0** - wrap a Hermes chat into a file for the next window.

![session-handoff hero - the next window](docs/assets/session-handoff-hero.png)

## What is in this repo

| File | What it is |
|------|------------|
| `skills/productivity/session-handoff/SKILL.md` | The rules. `version: 1.0.0` in frontmatter. |
| `docs/assets/session-handoff-hero.png` | 1536 x 1024 image above. |

```text
skills/productivity/session-handoff/
  SKILL.md
docs/assets/
  session-handoff-hero.png
```

This repo is the skill. It does not contain chat transcripts.

This is not the core slash `/handoff`. That command hands a live session to Telegram or Discord. This skill writes a file so a new chat can continue the work. The slug stays `session-handoff` so it does not collide with that builtin.

A made-up wrap looks like this. The file is short. The last three lines are what you paste into the next chat.

```text
# Handoff: Skill: lighthouse II

## TL;DR
The lighthouse skill now writes a nightly report. The cron job is not scheduled yet. Next window should add that job and stop.

## What was done
1. Wrote skills/productivity/lighthouse/SKILL.md. The file is 4,102 bytes.
2. Confirmed /lighthouse opens the last report. Exit 0.

## Open item(s)
1. Schedule the nightly job. Command: hermes cron create --name lighthouse-nightly

## Suggested skills
- lighthouse
```

```text
Read the handoff file created for this chat window titled "Skill: lighthouse II":
<dedicated handoff folder>/session-handoff-skill-lighthouse.md
Name the next chat window "Skill: lighthouse III"
```

## Install

```bash
git clone https://github.com/Unix-Dev-Ops/session-handoff.git
mkdir -p ~/.hermes/skills/productivity
cp -a session-handoff/skills/productivity/session-handoff \
  ~/.hermes/skills/productivity/
```

That lands at `~/.hermes/skills/productivity/session-handoff/`. Load it by name (`session-handoff`). Do not also copy it into a Hermes profile. A second copy stops tracking this tree the day either one is edited.

In a Hermes session:

```text
/reload-skills
/session-handoff
```

Optional args are the focus of the next session, not a filename:

```text
/session-handoff finish enabling the plugin
```

## What it does

`/session-handoff` writes a short markdown brief in the dedicated handoff folder for the active profile (or the main profile's equivalent), checks the path and byte size, then ends with a three-line prompt for the next window.

| Command | What it does |
|---------|----------------|
| `/session-handoff` | Wrap this window. |
| `/session-handoff <focus>` | Same wrap, with that focus in the open items. |

Handoff files are written to the dedicated handoff folder for the active profile, never to the OS temp directory. The file name is derived from the session title with spaces replaced by dashes, prefixed with `session-handoff-`. If that name already exists, append `-2`, `-3`, and so on.

A worthy title keeps its words. The next window only raises the Roman numeral (`II`, `III`, `IV`). A bad title (a cut fragment, a date, or `New chat`) is replaced with `Skill: <name>`, `Plugin: <name>`, or `Kind: Short name`.

The agent cannot rename a window that does not exist yet. Paste the three-line prompt into the new chat.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

**Vituvo** ([@Unix-Dev-Ops](https://github.com/Unix-Dev-Ops))

## License

[MIT](LICENSE) - Copyright (c) 2026 Vituvo
