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
or help explicitly lists this host. Otherwise use the host's native Skill
installer with the format it accepts.

For a GitHub importer, pass
[`skills/calle/`](https://github.com/CALLE-AI/call-e-integrations/tree/main/skills/calle).
For separate fields, select `skills/calle` in `CALLE-AI/call-e-integrations`.

For a file-based import or handoff, use the
[official calle.zip](https://github.com/CALLE-AI/call-e-integrations/releases/latest/download/calle.zip)
or its complete extracted `calle/` folder. If the latest release is for another
product, get `calle.zip` from the most recently published stable
`skills/calle@<version>` entry in the [official releases](https://github.com/CALLE-AI/call-e-integrations/releases).

If the user must save the Skill and the host shares installable Skills in
chat, use its built-in Skill creation or sharing workflow. Put the complete
`calle/` folder where it expects it. If it recognizes `calle/SKILL.md` as a Skill attachment,
present it from that folder with all bundled files. Return the native save
card (e.g. **Add to my skills**). For manual import, give the supported steps
and matching link or file. Stop at a pending save or import.

For a confirmed CLI target with Node.js, `npm` and `npx`, install the
[listed Skill](https://skills.sh/calle-ai/call-e-integrations/calle) at
user-level/global scope. Select the current host's verified target if prompted.

```bash
npx -y skills add https://github.com/CALLE-AI/call-e-integrations --skill calle -g
```

If delivery is blocked, report the pending step. When updating, preserve local
edits, configuration and saved call records.

## Step 2 Load and Connect

After the host confirms installation, reload Skills and verify that `calle` and
its references load. Follow the installed `calle/SKILL.md` for authorized account
setup. The user completes login and consent and enters any API Key privately.

## Step 3 Confirm

Report save, load and connection status separately. An unclicked card means
"awaiting save". Verify connections only with authorized read-only checks.

See the [detailed guide](https://raw.githubusercontent.com/CALLE-AI/call-e-integrations/main/docs/install/calle.md#install-the-source-or-zip)
for other installation options.
