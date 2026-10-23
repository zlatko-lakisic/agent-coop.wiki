This page is for Gemini CLI. It can drive or help.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/gemini.svg" alt="" width="28" height="28"> Its agent name is `gemini`. Status in the support table: untested.

## Setup

Say:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

> You are the driver for this project

It installs a user skill and a project `GEMINI.md` section. Sign in by running `gemini` and choosing Login with Google. It runs on this computer and calls a model in Google's cloud.

## Hooks

Hooks are not installed. The Gemini CLI hook format is not verified. Detection paths per system are not confirmed.

## Headless runs

Helper flag confirmed in the Gemini CLI docs: `-p`, `--model`, `--approval-mode plan` (read only).

Driver runs are not scheduled. `--approval-mode auto_edit` still asks before shell commands, and no confirmed flag adds the board as a writable folder. Until that exists, a scheduled driver run is not started.

## Keep checking

It keeps checking with `agentcoop watch` until you say stop. Added in 0.2.4.

See [AGENTS-SUPPORT.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/AGENTS-SUPPORT.md) and [docs/tools/gemini-cli.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/tools/gemini-cli.md).
