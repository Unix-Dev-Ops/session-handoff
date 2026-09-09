# GitHub setup - session-handoff (Hermes skill)

Do this in the browser. Takes ~3 minutes.

## What you are creating

| Field | Value |
| --- | --- |
| Owner | **Unix-Dev-Ops** |
| Repo name | **session-handoff** |
| Visibility | **Public** |
| Description | `Hermes Agent skill: wrap a chat into a /tmp handoff file and continue in the next window` |
| Initialize | **No** README, **No** .gitignore, **No** license (local repo already has all of that) |

This is a **Hermes drop-in skill** under `skills/productivity/`.  
It is **not** the core `/handoff` messenger command.

## Step 1 - Create empty repo on GitHub

1. Open: https://github.com/new
2. Owner: **Unix-Dev-Ops**
3. Repository name: **session-handoff**
4. Public
5. Description: paste the line from the table above
6. **Uncheck** "Add a README file"
7. **Uncheck** .gitignore / license
8. Click **Create repository**

You should land on an empty repo page with push instructions. Stop there.

## Step 2 - Tell Hermes / me

Reply in chat:

```text
Repo created. Push session-handoff.
```

I will run from `~/.hermes/hermes-skills-manager/local/session-handoff/`:

```bash
git remote add origin git@github.com:Unix-Dev-Ops/session-handoff.git
git push -u origin main
```

## Step 3 - After first push (you, in GitHub UI)

### About box

- Website: `https://hermes-agent.nousresearch.com/` (optional)
- Topics: `hermes-agent`, `hermes-skill`, `session`, `handoff`, `productivity`

### What friends install

```bash
git clone https://github.com/Unix-Dev-Ops/session-handoff.git
cp -a session-handoff/skills/productivity/session-handoff \
  ~/.hermes/skills/productivity/
```

Then in Hermes: `/reload-skills` then `/session-handoff`

## Do not

- Do not name the GitHub repo `handoff` (collides with Hermes core `/handoff` in every README search)
- Do not commit `.env`, tokens, or live `/tmp` handoff files
- Do not copy host-specific session transcripts into this repo
