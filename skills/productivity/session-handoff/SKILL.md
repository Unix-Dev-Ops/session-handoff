---
name: session-handoff
description: "Use when wrapping a chat into a file for the next session."
version: 1.0.0
author: Vituvo
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [sessions, handoff, continuation, productivity]
    category: productivity
    related_skills: [session-librarian, showskills]
---

# session-handoff

Hermes skill for ending a chat window cleanly: compact the current conversation into a disk-verified handoff file, then give the user a one-click prompt that opens the next window with a Roman-numeral title.

This is **not** the Hermes core command `/handoff`. Core `/handoff` transfers a live session to Telegram, Discord, or another gateway platform. This skill writes a file so a **new** agent in a **new** chat can continue the work.

Slash (after this skill is installed under `~/.hermes/skills/`): **`/session-handoff`**

Optional args after the slash are the focus of the *next* session, not a filename.

```text
/session-handoff
/session-handoff finish the showskills plugin enable path
```

## Overview

Long Hermes Desktop chats die in two ways: the context window fills, or the human starts a fresh window and the next agent has no idea what was decided. This skill is the standard wrap.

You (the agent) must:

1. Write a handoff markdown file to the dedicated handoff folder for the active profile (see Procedure 2).
2. Verify it on disk (path + byte size).
3. End the reply with a fenced three-line prompt the user can paste into a new chat.

Do not claim you renamed the next window. You cannot. The prompt tells the *user* what to name it.

## When to Use

Use this skill when any of these are true:

- The user types `/session-handoff`.
- The user asks to wrap, continue in a new chat, write a handoff file, or "pass this to the next window."
- The session is about to be compacted or abandoned and the work is not done.
- You are about to hit context limits and the next agent will need a cold start.

Do **not** use this skill when:

- The user wants `/handoff` to a messenger (Telegram/Discord). That is the core command.
- The user only wants a title change (`/title`). No file.
- The user wants to fork in-place (`/branch`). Same session store, not a new window.

## Slash vs core `/handoff`

| Token | Owner | Effect |
| --- | --- | --- |
| `/session-handoff` | this skill | Summarize, write a file in the dedicated handoff folder for the active profile, emit the three-line next-window prompt |
| `/handoff` | Hermes core (`COMMAND_REGISTRY`) | Hand the *current* session to a messaging platform |

Hermes skips auto-registering a skill slash when the slug collides with a builtin. That is why the old local skill named `handoff` could never own `/handoff`. Never rename this skill back to `handoff`.

If someone types `/handoff` expecting a file, stop and say: use `/session-handoff`.

## Procedure

### 1. Resolve titles

- **Current window title:** read `sessions.title` from the session store. Do not use `hermes sessions list`. That table cuts the Title column at about 25 characters, and the cut name then lands in the handoff prompt.
  `sqlite3 "$HERMES_HOME/state.db" "SELECT title FROM sessions WHERE id='$HERMES_SESSION_ID';"`
  `$HERMES_HOME` is this session's profile home. Fall back to the list only if the row is empty or the title is NULL. Use the stored title, not a guess from the first user line, when that title is already worthy.
- **Worthy title:** `Kind: Name` plus an optional trailing Roman numeral. Examples: `Skill: read-doc III`, `Plugin: Fleet Plugin II`. A title is worthy when it names the actual work and is not a cut fragment, a date, or a generic label like `New chat`.
- **If the stored title is worthy:** keep the words. The next window title is that title with the trailing Roman numeral incremented by 1. No numeral means append ` II`.
- **If the stored title is not worthy:** build a base title, rename this session to it, and give the next window that base plus ` II`.
  - The work is a skill: `Skill: <skill name>`
  - The work is a plugin: `Plugin: <plugin name>`
  - Otherwise: `Kind: Short name`, where Kind is the thing being worked on and Short name is the specific item.
  - Rename this session with `hermes sessions rename "$HERMES_SESSION_ID" "<base title>"`. That writes the title the Desktop sidebar reads from `state.db`. Re-read the title before you claim the tab changed. You still cannot rename a window that does not exist yet. The three-line prompt names the next window.
- If the user passed args, those args describe the next session's focus. Put that in the handoff TL;DR and Open items. Do not put args in the filename unless they are a short slug. Args do not replace a worthy title.

### 2. Write the file

Save under the dedicated handoff folder for the active profile:

- In a profile session: `$HERMES_HOME/docs/session-handoff-files/` (for example `~/.hermes/profiles/<profile>/docs/session-handoff-files/`)
- In the main/default profile: `~/.hermes/docs/session-handoff-files/`

Never use the OS temp directory (`/tmp` or `%TEMP%`). Those folders are pruned and the handoff would be deleted. Create the folder with `mkdir -p` if it does not exist.

- File name: the session tab title with spaces replaced by dashes, prefixed with `session-handoff-` and suffixed with `.md`. For example, the title `Skill: lighthouse II` becomes `session-handoff-skill-lighthouse-ii.md`. Strip punctuation such as colons.
- If a file with that name already exists in the dedicated folder, do not overwrite it and do not add a date. Add `-2`, then `-3`, `-4`, and so on until a free name is found: `session-handoff-skill-lighthouse-ii-2.md`, `session-handoff-skill-lighthouse-ii-3.md`.

Do **not** write into the workspace, `~/.hermes/skills/`, or git trees.

Redact secrets: API keys, tokens, passwords, `.env` values, personal addresses, auth headers. If a value looks like a secret, omit it and say so in Reference ("redacted").

Do not paste whole specs, diffs, or books. Link the path or URL.

### 3. Document structure

Use this order. Drop a section only if it has no content.

1. **TL;DR** - one paragraph: what happened + what is still open. The next agent should be able to act from this alone.
2. **Environment** - machine, install paths, versions, models/tools that affect the work. Facts only.
3. **What was done** - numbered, disk-verified items. Each line is action + evidence (command output, file path, version). No "we discussed."
4. **Open item(s)** - the actually actionable leftovers. Each item has a next step (command, URL, or decision). This is the most important section after TL;DR.
5. **Reference** - config values, how something works, gotchas. Not a todo list.
6. **Suggested skills** - skills the next agent should `skill_view` before acting.
7. **Reference: related sessions** - `@session:<id>` links. Do not dump transcripts.

### 4. Verify the write

After `write_file` (or equivalent):

- Confirm the path exists
- Report **absolute path** and **byte size** in your reply
- Disk evidence wins. A successful tool call is not proof the body is correct. Re-read if the write was large or the next agent will treat TL;DR as law

### 5. Emit the handoff prompt (always)

End the reply with a **fenced code block** (copy-paste, one click) containing exactly three lines, placeholders filled:

```
Read the handoff file created for this chat window titled "<CurrentWindowTitle>":
<handoff file path>
Name the next chat window "<NextWindowTitle>"
```

Rules:

- `<CurrentWindowTitle>` - title of the window being wrapped
- `<handoff file path>` - absolute path just verified
- `<NextWindowTitle>` - current title with Roman numeral + 1 (below)
- The code block is an instruction **to the user**. Do not claim you renamed anything
- Do not wrap those three lines in extra prose inside the fence

## Roman numerals for the next title

Parse a trailing Roman numeral on the current title (space + numeral at the end).

- No numeral (`Skill: lighthouse`) -> append ` II` -> `Skill: lighthouse II`
- ` II` -> ` III`
- ` III` -> ` IV`
- ` IV` -> ` V`
- And so on

Conversion:

1. Strip trailing whitespace
2. If the last token is in `{I, II, III, IV, V, VI, VII, VIII, IX, X, XI, XII, XIII, XIV, XV, XVI, XVII, XVIII, XIX, XX, ...}` treat it as the current ordinal
3. Integer += 1, render Roman, join with a single space

Common values:

| n | Roman |
| --- | --- |
| 1 | I (we skip emitting I; the first sequel is II) |
| 2 | II |
| 3 | III |
| 4 | IV |
| 5 | V |
| 6 | VI |
| 7 | VII |
| 8 | VIII |
| 9 | IX |
| 10 | X |

If the title already ends in ` II` and the user is wrapping *this* sequel, next is ` III`. Do not jump to `IV`. Do not use Arabic `2`.

## What the next agent should do with the prompt

The three-line prompt is the first user message in the new window. The next agent:

1. Reads the file (tools, not memory)
2. Names/renames that session to `<NextWindowTitle>` if it can (`hermes sessions rename <id> ...`). If it cannot change the Desktop tab title, it still uses that string in `/title` or `hermes sessions rename`
3. Loads **Suggested skills** before acting
4. Picks up **Open item(s)** - does not redo **What was done**

## Install path

After the copy in the README, Hermes loads:

```text
~/.hermes/skills/productivity/session-handoff/SKILL.md
```

Do not also copy it into a profile `skills/` folder. A second copy wins over this one and stops tracking the install.

Standing rule: wrapping a chat for a new window uses `/session-handoff`. Builtin `/handoff` is messenger-only.

After install or rename, the user (or you, if asked) should `/reload-skills` so `/session-handoff` appears. This session's slash map is frozen until reload or a new session.

Do not patch `hermes_cli/commands.py` to steal `/handoff`.

## Common Pitfalls

- **Calling it `/handoff`.** Builtin wins. The file never gets written. Use `/session-handoff`.
- **Skipping disk verify.** Next agent reads a missing path and stalls.
- **Title copied from `hermes sessions list`.** The Title column cuts at about 25 characters. Query `sessions.title` in `$HERMES_HOME/state.db` by `HERMES_SESSION_ID` instead.
- **Rewriting a worthy title.** If it already names the work, only the Roman numeral changes.
- **Claiming the Desktop tab changed without a re-read.** `hermes sessions rename` writes the store. Re-read `sessions.title` before you say the tab shows the new name.
- **Writing into `/tmp`.** Temp folders are pruned. Use the dedicated handoff folder for the active profile instead.
- **Dumping the whole chat.** The file is a brief, not a transcript. Use `@session:` links.
- **Inventing Open items.** If nothing is open, say so. Do not pad.
- **Leaving secrets in.** Redact. Prefer "token in `.env` as XAI_API_KEY" over the value.
- **Claiming you renamed the next Desktop tab.** You did not. The user pastes the prompt.
- **Arabic sequel numbers.** `Skill: lighthouse 2` is wrong. `Skill: lighthouse II` is right.
- **Re-doing completed work** in the next session because What was done was vague. Each done item needs a path or command output.
- **disable-model-invocation.** That is Claude Code frontmatter. Hermes ignores it for slash registration. Do not add it back; we *want* `/session-handoff` to load this body into the model.

## Verification Checklist

- [ ] File exists at an absolute path inside the dedicated handoff folder for the active profile (`$HERMES_HOME/docs/session-handoff-files/` or `~/.hermes/docs/session-handoff-files/` for the main profile)
- [ ] Byte size reported in the reply
- [ ] TL;DR is one paragraph and actionable alone
- [ ] Open items have concrete next steps
- [ ] Secrets redacted
- [ ] Suggested skills listed (or section omitted because none)
- [ ] Reply ends with the three-line fenced prompt
- [ ] Next title uses Roman numerals, not digits
- [ ] No claim that the next window was renamed by the agent
- [ ] You did not invoke core `/handoff`

## Examples

User: `/session-handoff`

You write `session-handoff-skill-lighthouse.md` in the dedicated handoff folder for the active profile. On a profile session that path looks like `~/.hermes/profiles/<profile>/docs/session-handoff-files/session-handoff-skill-lighthouse.md`. On the main profile it looks like `~/.hermes/docs/session-handoff-files/session-handoff-skill-lighthouse.md`.

```
Read the handoff file created for this chat window titled "Skill: lighthouse":
<dedicated handoff folder>/session-handoff-skill-lighthouse.md
Name the next chat window "Skill: lighthouse II"
```

User: `/session-handoff enable showskills plugin only`

Same structure, but TL;DR and Open items are scoped to enabling the plugin. Do not drag in parked work (Botmaker, etc.) unless it blocks that focus.

## Related

- `session-librarian` - rename/archive sessions; does not write a handoff file
- `showskills` - catalog of skills; `/showskills` is a plugin slash
- Hermes core `/title`, `/branch`, `/save` - different jobs
