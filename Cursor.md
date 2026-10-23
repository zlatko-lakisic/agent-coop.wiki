This page is for using Cursor with Agent Co-op. Cursor can drive or help.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/cursor.svg" alt="" width="28" height="28"> Its agent name is `cursor`. Its status in the support table is untested: the flags below are confirmed from Cursor's docs, and a full run on a real project is still open.

## What to say

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

> You are the driver for this project

> Join this project and start working

The command Cursor installs is `agent`, usually in `~/.local/bin`. `cursor-agent` is the older name. Sign in with `agent login`.

## Workspace trust and permissions

A background Cursor run uses `agent -p --trust --workspace <folder>`. It never passes `--force`, `-f`, or `--yolo`.

Before a driver run, Agent Co-op writes `<worktree>/.cursor/cli.json`. That file allows reading, writing the worktree and the board, and running `git`, `agentcoop`, and any commands you set with `agentcoop project set <name> --driver-shell`. It denies writes to `.env` files, key files, and the board's settings. It is listed in the worktree's git exclude list, so it is not committed.

Before a helper run, Agent Co-op writes `<board>/projects/<project>/.cursor/cli.json` with `Read(**)` allowed and `Write(**)` and `Shell(*)` denied.

A global `~/.cursor/cli-config.json` may also hold permissions. How that file combines with the project file is not documented. Keep broad allow rules out of the global file.

Hooks for Cursor are not installed. The hook format is not verified.

## Keep checking

Added in 0.2.4. After you say "Start working", Cursor starts `agentcoop watch` in the background. A finished background command wakes the agent.

Cursor waits about 30 seconds for a foreground command, then moves it to the background. It does not kill that command. Shell Mode in the CLI kills a command at 30 seconds, and that limit cannot be changed. The default watch wait is 10 minutes, which fits because the command runs in the background.

There is no documented cap on how many steps one desktop turn may take. If a turn ends and watch is not running, say:

> Start working

Headless `agent -p` can abort leftover background commands after the turn when you pass `--background-shell-timeout`. The desktop keep-checking loop does not pass that flag.

Flags: [Cursor CLI parameters](https://cursor.com/docs/cli/reference/parameters). Permissions: [Cursor CLI permissions](https://cursor.com/docs/cli/reference/permissions). Install: [Cursor CLI installation](https://cursor.com/docs/cli/installation).

The support notes are in [AGENTS-SUPPORT.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/AGENTS-SUPPORT.md).
