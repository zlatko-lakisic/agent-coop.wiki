This page is for Claude Code. It can drive or help.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/claude.svg" alt="" width="28" height="28"> Its agent name is `claude_code`. Status in the support table: untested. The background flags below are confirmed from Claude Code's docs.

## Setup

Say:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

> You are the driver for this project

or:

> Join this project and start working

Sign in with `claude auth login`. Connect writes a user skill and user hooks. A project where Claude Code is the driver also gets project hooks.

## Hooks

Added with the first hook support. `SessionStart` and `UserPromptSubmit` run `agentcoop check --as claude_code --summary`. Outside a project that command stays quiet. Existing hooks are kept.

The exact permission keys for a read-only lock are not confirmed, so a lock file is not installed. Detection paths per system are not confirmed.

## Headless runs

Background flags confirmed in Claude Code's docs: `-p`, `--model`, `--tools`, `--permission-mode plan` and `dontAsk`, `--add-dir`, `--allowedTools`, `--disallowedTools`.

Helper runs use plan mode with Read, Grep, and Glob only. Driver runs use `dontAsk` and `--add-dir` for the board.

## What is verified and what is planned

Verified from docs, not from a recorded end-to-end run in this repo: the flags above, sign-in, and the hook events. Still open: the exact read-only permission keys, and detection paths per system.

It keeps checking with `agentcoop watch` until you say stop. Added in 0.2.4.

See [AGENTS-SUPPORT.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/AGENTS-SUPPORT.md) and [docs/tools/claude-code.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/tools/claude-code.md).
