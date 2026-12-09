# CALL-E Installation Guide

Honor the user's explicit choice of integration.

## Official CALL-E App for ChatGPT, Codex, and Dot

On ChatGPT, Codex, or Dot, prefer the official
[CALL-E app](https://chatgpt.com/plugins/plugin_asdk_app_6985b1b1d23081919592a355865b08c2?q=CALL-E)
if supported. Open the listing to install or connect it. If unavailable or the
user requests the standalone Skill, continue below.

## Step 1 Install

<!-- sync-with: docs/install/calle.md#install-the-source-or-zip -->

Deliver `calle` to the user's personal Skill library. Use the Skills CLI only
if you can run it and its [supported-agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
or help explicitly lists this host. Otherwise, **download the
[official calle.zip](https://github.com/CALLE-AI/call-e-integrations/releases/latest/download/calle.zip)
first**. If the latest release is for another product, get `calle.zip` from
the most recently published stable `skills/calle@<version>` entry in the
[official releases](https://github.com/CALLE-AI/call-e-integrations/releases).

If the host can share Skills in chat, use its built-in Skill creation or
sharing workflow. Extract the complete `calle/` folder to the location that
workflow expects, preserving every file. Use its attachment tool to present
`calle/SKILL.md` from that folder as a Skill with its bundled files. Return
the native **Add to my skills** card and leave the save button for the user.

On hosts without in-chat Skill sharing, use the native importer. If only
manual import is available, attach `calle.zip` and report the import as pending.

For an importer that requires a GitHub directory, use
[`skills/calle/`](https://github.com/CALLE-AI/call-e-integrations/tree/main/skills/calle).
For separate fields, select `skills/calle` in `CALLE-AI/call-e-integrations`.
For folder uploads, use the complete extracted `calle/` folder.

For a confirmed CLI target with Node.js, `npm` and `npx`, install the
[listed Skill](https://skills.sh/calle-ai/call-e-integrations/calle) at
user-level/global scope. Replace `<agent>` with the supported target identifier.

```bash
npx -y skills add https://github.com/CALLE-AI/call-e-integrations --skill calle -g --agent <agent>
```

If delivery is blocked, report the pending step. When updating, preserve local
edits, configuration and saved call records.

## Step 2 Load the saved Skill

After saving, reload Skills and verify that `calle` and its references load
from the installed source. Follow `calle/SKILL.md` for account setup only
when asked to connect or use CALL-E.

## Step 3 Confirm

Report save, load and connection status separately. An unclicked card means
"awaiting save". Verify connections only with authorized read-only checks.

See the [detailed guide](https://raw.githubusercontent.com/CALLE-AI/call-e-integrations/main/docs/install/calle.md#install-the-source-or-zip)
for other installation options.
