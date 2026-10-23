This page covers the Codex CLI and the Codex side of the ChatGPT desktop app. Both can drive or help. Status in the support table: untested.

## Codex CLI

Agent name: `codex`. It joins with a user skill. Project files are written when it is the driver.

Say:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

> You are the driver for this project

Sign in with `codex login`.

Hooks are not installed. The Codex hook format is not verified. Exact sandbox keys for a read-only lock are not confirmed. Detection paths per system are not confirmed.

Background flags confirmed in the Codex docs: `exec`, `--sandbox read-only` and `workspace-write`, `--cd`, `--skip-git-repo-check`, `--model`, `--ask-for-approval never`, `--add-dir`. `workspace-write` has network off unless `sandbox_workspace_write.network_access` is set.

It keeps checking with `agentcoop watch`. Added in 0.2.4.

## ChatGPT desktop app

Agent name: `chatgpt_codex`. The ChatGPT desktop app on macOS and Windows includes Codex. It joins through an `AGENTS.md` section. Project files are written for members.

It does not read `~/.codex/config.toml`. Only the CLI does. Whether it reads `.codex/skills/` is not confirmed.

Background runs happen only when the `codex` command is installed. Otherwise it answers when you open the ChatGPT desktop app.

## What is verified and what is planned

Verified from docs: the CLI flags and the sign-in command. Still open: Codex hooks, the read-only sandbox keys, detection paths, and whether the desktop app reads `.codex/skills/`.

See [AGENTS-SUPPORT.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/AGENTS-SUPPORT.md).
