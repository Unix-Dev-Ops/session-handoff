# Contributing to session-handoff

This repo ships a **Hermes skill**, not a chat-export tool. Keep `SKILL.md` as the law.

## Maintainer

| Role | GitHub |
| --- | --- |
| Author / primary maintainer | [@Unix-Dev-Ops](https://github.com/Unix-Dev-Ops) (Vituvo) |

## Ground rules

1. **Scope** - Agent procedure for wrapping a Hermes session into a temp-dir brief. No messenger adapters, no session-store dumps, no secrets, no host names.
2. **Name is load-bearing** - The skill slug must stay `session-handoff` so `/session-handoff` does not collide with core `/handoff`.
3. **One concern per PR.**
4. **Verify** - `SKILL.md` stays valid YAML frontmatter (`name`, `description` starting with `Use when`, `version`, `license`). Description must fit Hermes' short index budget (one sentence, period at the end).
5. **No em dashes** in skill prose. Use a hyphen.
6. **Paths** - Write `~/.hermes`, never a home-directory username. Windows temp is the `TEMP` folder, not `/tmp`.

## Workflow

```bash
git clone https://github.com/Unix-Dev-Ops/session-handoff.git
cd session-handoff
git checkout -b feat/short-description
# edit skills/productivity/session-handoff/SKILL.md
git add -A
git commit -m "feat: short description"
git push -u origin HEAD
```
