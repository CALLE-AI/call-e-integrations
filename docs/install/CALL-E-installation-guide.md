# CALL-E Installation Guide

Identify the current host and honor the user's explicit choice of integration.

## Official CALL-E App for ChatGPT, Codex, and Dot

For ChatGPT, Codex, and Dot, prefer the official
[CALL-E app](https://chatgpt.com/plugins/plugin_asdk_app_6985b1b1d23081919592a355865b08c2?q=CALL-E)
when the current chat or task supports it. Open the listing to install or
connect it if needed.

If the app is unavailable or the user requests the standalone `calle` Skill,
follow the steps below on hosts that support standalone Skills.

## Standalone Skill for Manus

In Manus chat, handle "Install CALL-E for me" here. If the user's personal
Skills library already lists `calle`, reuse it and continue at Step 2.
Otherwise, download the [official calle.zip](https://github.com/CALLE-AI/call-e-integrations/releases/latest/download/calle.zip).
If the repository's latest release is for another product, get `calle.zip`
from the most recently published stable `skills/calle@<version>` entry in the
[official releases](https://github.com/CALLE-AI/call-e-integrations/releases).

Follow the delivery instructions in Manus's built-in Skill creation workflow.
Extract the complete `calle/` folder into its Skills directory, preserving all
bundled files. Use the workflow's attachment tool to present that folder's
`SKILL.md` as a Skill in your reply so the user can click **Add to my skills**.
The task folder stages the files. Report "awaiting save" until Manus confirms
the personal library entry. If the workflow fails to produce a card, attach
the official ZIP for manual import and report the remaining step. End the
reply at either handoff.

## Step 1 Install

<!-- sync-with: docs/install/calle.md#install-the-source-or-zip -->

Install the standalone `calle` Skill listed on
[skills.sh](https://skills.sh/calle-ai/call-e-integrations/calle).
Prefer the Skills CLI when it supports the current host and command execution
is available. Confirm the target using the
[supported-agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)
or available CLI help. **If your agent is missing from the list, try installing
`calle` with your agent's own Skill installer or import interface.** Use that
same method if CLI support is unclear or you cannot run the CLI.

For a supported host with Node.js, `npm` and `npx` available, install at
user-level/global scope:

```bash
npx -y skills add https://github.com/CALLE-AI/call-e-integrations --skill calle -g
```

Select the current host's verified supported agent target.

For the agent's own installer, use the format it accepts, such as a repository
URL with subdirectory selection, a Skill directory URL, or a complete folder or ZIP.
Use an entry point for standalone Skills; plugin marketplace installation is
a separate integration route.

For an importer that accepts GitHub URLs of Skill directories, use the complete
[`skills/calle/` directory](https://github.com/CALLE-AI/call-e-integrations/tree/main/skills/calle).
This directory URL points to the folder containing `SKILL.md`.
An importer may not discover nested Skills from the repository root. If the
host accepts folder or ZIP uploads instead, import the complete Skill directory
with `SKILL.md` and all bundled references.

If neither route is available to the Agent, provide confirmed user steps through
the host's supported interface and report installation as pending. If the host
cannot load Skills, report that limitation; downloading from GitHub alone does
not install a usable Skill.

Preserve local edits, configuration and saved call records when updating an
existing installation.

## Step 2 Load and Connect

Reload or rediscover Skills, then read and follow the installed `calle/SKILL.md`
before account setup. Use its MCP/API connection and verification instructions.

Let the user complete any required browser login and consent. API Keys must be
saved in supported private configuration; never request or paste them in chat.

## Step 3 Confirm

Verify that `calle` is loaded from the installed source with its references
available. Perform only authorized read-only checks of the selected connection;
do not place a call as part of installation verification.

Report installation, Skill loading and account connection separately. State any
pending user actions, unsupported capabilities or unverified checks.

For additional installation options, see the
[detailed guide](https://raw.githubusercontent.com/CALLE-AI/call-e-integrations/main/docs/install/calle.md#install-the-source-or-zip).
