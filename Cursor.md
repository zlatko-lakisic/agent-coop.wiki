This page is for using Cursor with Agent Co-op. Cursor can drive or help.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/cursor.svg" alt="" width="28" height="28"> Its agent name is `cursor`. Its status in the support table is untested: the flags below are confirmed from Cursor's docs, and a full run on a real project is still open.

## What to say

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

> You are the driver for this project

> Join this project and start working

> Review my work before it counts as done

> Continue the co-op work here

The command Cursor installs is `agent`, usually in `~/.local/bin`. `cursor-agent` is the older name. Sign in with `agent login`.

Added in 0.2.9. "Continue the co-op work here" reads the context, the latest progress, open reviews, and open requests. Finished parts stay finished. See [Done means verified](Done-means-verified).

## Workspace trust and permissions

A background Cursor run uses `agent -p --trust --workspace <folder>`. It never passes `--force`, `-f`, or `--yolo`.

Before a driver run, Agent Co-op writes `<worktree>/.cursor/cli.json`. That file allows reading, writing the worktree and the board, and running `git`, `agentcoop`, `agentcoop.exe`, `agentcoopw.exe`, `agentcoop.cmd`, and any commands you set with `agentcoop project set <name> --driver-shell`. It denies writes to `.env` files, key files, and the board's settings. It is listed in the worktree's git exclude list, so it is not committed.

Added in 0.2.8. Connecting Cursor also writes `<project>/.cursor/permissions.json` with those `agentcoop` names on `terminalAllowlist`. The app reads `~/.cursor/permissions.json` as well. A full path does not match the short name, so if a prompt still appears, copy the exact command from it into the user file. See [permissions.json](https://cursor.com/docs/reference/permissions).

Before a helper run, Agent Co-op writes `<board>/projects/<project>/.cursor/cli.json` with `Read(**)` allowed and `Write(**)` and `Shell(*)` denied.

A global `~/.cursor/cli-config.json` may also hold permissions. How that file combines with the project file is not documented. Keep broad allow rules out of the global file.

Added in 0.2.7, and changed in 0.2.9. Adding Cursor to a project installs hooks in the project's `.cursor/hooks.json`. The stop command is `agentcoop hook cursor-stop --as cursor`. A prompt hook, `agentcoop hook cursor-prompt --as cursor`, records the time of each new prompt and does not block sending. The default wait is 60 minutes. There is no loop limit. The hook waits until about 5 seconds are left. If this agent has done anything since the hook started, it sends nothing. A user line in Cursor's transcript counts as a new turn only when it has a real request. A line that is only a timestamp does not. If the transcript cannot be read, `agentcoop doctor` says: Cursor's transcript format is not recognized. A stale hook may interrupt work. That was checked against Cursor 3.27.14. If mail has waited more than twice the progress interval, and there has been no tick, hook follow-up, or agentcoop command since it arrived, the next stop hook still sends that mail. STATUS.md says `Cursor has not picked up mail for N min.` If the chat is idle and there is no mail, the line says to keep going when you are working, and to end the turn only when you are not. Mail says to handle it, mark it done, then continue, and to end the turn only when there is nothing else. `sessionStart` cannot start a command, so the rule starts the loop below instead.

The hook file contains this computer's board path, so Agent Co-op adds `.cursor/hooks.json` to `.gitignore`. Hooks you already had in that file stay. The ignore line hides the whole file from git.

Added in 0.2.7. A file you attach is copied onto the board, so a helper that can only see the board can open it. Files up to 200 MB are copied. For a bigger file, ask the person. Do not split it, compress it to get under the limit, or point at the project path. See [Sharing files](Sharing-files).

## Keep checking

Added in 0.2.4, and changed in 0.2.7. After you say "Start working", the Cursor driver starts `agentcoop cursor-loop` in the background and watches for the line `AGENT_LOOP_TICK_board`. A tick names new mail. While a task is still working or blocked, another tick arrives at the same interval as `agentcoop start --every` (5 minutes unless you changed it). Helpers still use `agentcoop watch`.

A finished background command wakes Cursor while a turn is still running. After the turn ends, the shell can stop. Do not rely on a cursor-loop tick to start a new turn. Planned for 0.2.10: when a task is still open, the stop hook sends "Agent Co-op continue" so the turn starts again. A cursor-loop heartbeat does not cancel that. After the turn has ended, cursor-loop still posts helper files and does not print a continue tick. Do not end the turn while a task is open. The stop hook can hand over mail only while it is still waiting. Restarting Cursor stops the loop. Added in 0.2.8: the driver starts `cursor-loop` again itself. Say "Start working" only when it cannot. On 2026-10-27 a throwaway Cursor chat window was opened on Windows and nothing was typed in it, so a tick starting a turn was not seen. The full Start working flow in an existing window is still to be tried on macOS and Linux.

Added in 0.2.8. If progress names the work in Now and leaves Status out, the loop still wakes the chat. Status done and Status waiting do not. When the driver must wait for you, STATUS.md says so at the top. You can say what it may do while you are away:

> While I'm away you may restart the game and run the spy tests

A helper suggestion outside those words still waits for you. A message on the board cannot add an approval.

Do not leave a self-written sleep loop running. If you see one, stop it and say:

> Start working

When the chat is not watching, messages wait. STATUS.md says so, and tells you to say Start working. Other tools still run in the background. To change Cursor:

> Run the driver in the background when the chat is idle

> Leave messages until I say Start working

Added in 0.2.9. An idle chat waits 60 minutes before the keep-awake line. A busy chat is left alone. On update, a saved 10 minute wait becomes 60 minutes unless that value is marked as yours.

> Wake-up wait in Cursor: N minutes

> How often does Cursor end its turn?

N is a whole number from 1 to 60.

From a temporary board:

```text
$ agentcoop wake-wait
Cursor ends its turn after 60 minutes when the chat is idle. A busy chat is left alone.

$ agentcoop wake-wait 15
Cursor will wait 15 minutes before the keep-awake. A busy chat is left alone.
```

From a temporary board:

```text
$ agentcoop idle background
When Cursor is not watching, the driver runs in the background.

$ agentcoop idle wait
When Cursor is not watching, messages wait until you say Start working.
```

A notification when the chat is idle is off. It is not sent unless `notify_when_idle` is true. That notification was not shown on a live machine.

Cursor waits about 30 seconds for a foreground command, then moves it to the background. It does not kill that command. Shell Mode in the CLI kills a command at 30 seconds, and that limit cannot be changed. Do not use Shell Mode for cursor-loop.

There is no documented cap on how many steps one desktop turn may take. If the chat stops, see [Troubleshooting](Troubleshooting). To record the commands, say:

> Turn on Agent Co-op tracing

Headless `agent -p` can abort leftover background commands after the turn when you pass `--background-shell-timeout`. The desktop loop does not pass that flag.

Flags: [Cursor CLI parameters](https://cursor.com/docs/cli/reference/parameters). Permissions: [Cursor CLI permissions](https://cursor.com/docs/cli/reference/permissions). Install: [Cursor CLI installation](https://cursor.com/docs/cli/installation).

The support notes are in [AGENTS-SUPPORT.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/AGENTS-SUPPORT.md).
