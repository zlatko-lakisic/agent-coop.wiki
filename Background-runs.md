This page is for the timer that checks the board every few minutes, and for the separate folder a scheduled driver uses. Added in 0.2.0. The skip when an agent is already watching was added in 0.2.4.

## Start, stop, and now

Say:

> Start the co-op

> Stop the co-op

> Check the board now

`start` turns the timer on. The default gap is 5 minutes (`--every 5`). `stop` turns it off. `now` runs one round immediately. An agent starts only when it has mail.

Added in 0.2.7. When a Cursor driver's chat is not watching, the round leaves its mail in place. STATUS.md says `cursor is not watching` and tells you to say Start working. Say "Run the driver in the background when the chat is idle" if you want the headless run instead. Claude Code and the other tools still start when they have mail.

From a temporary board before start:

```text
$ agentcoop status
Schedule: off.
Last round: none yet.
```

`status` also lists each agent, whether it can run in the background, whether it has new mail, and how many runs it has used today. The default cap is 48 runs a day.

## Which timer

* macOS: a LaunchAgent, `~/Library/LaunchAgents/com.agentcoop.tick.plist`, label `com.agentcoop.tick`.
* Linux: systemd user units `agentcoop-tick.service` and `agentcoop-tick.timer` when `systemctl --user` works. Otherwise cron.
* Windows: Task Scheduler task `AgentCoop\Tick`. The task uses `agentcoopw.exe` when that file is present, so a console window does not pop up. See [Install on Windows](Install-on-Windows).

If this computer has neither a user scheduler nor cron, `agentcoop start` exits and prints the `agentcoop tick` line to run yourself.

Scheduled helpers answer read-only. The schedule posts their reply. They do not run `agentcoop send` themselves.

## The driver worktree

A scheduled driver works in a separate copy of the project, on the branch `agentcoop/auto`. Your own checkout stays where it is. You review with `git diff <your branch>...agentcoop/auto`. `agentcoop status` shows commits waiting there.

During that run, git goes through a shim at `<board>/bin/shims/git`. The shim blocks:

* `push`
* `switch`
* `rebase`
* `worktree`
* `checkout` that changes branch (`-b`, `-B`, `--orphan`, `--detach`, or a branch name)
* `reset --hard`
* `branch -d` and `branch -D`

`checkout` of a file that already exists in the work tree is allowed. Your own git, outside that run, is unchanged.

The run sets `AGENTCOOP_UNATTENDED=1` and `AGENTCOOP_AGENT` to the agent name. A Cursor driver also gets `.cursor/cli.json` in the worktree and never gets `--force`. It cannot write the board's `bin` folder, so it cannot replace the shim.

Other tools are given write access to the board by their own settings. The shim is a second layer, not a guarantee, for those tools.

A run that is not signed in is reported and does not count as one of the three failures. An empty helper reply counts as a failure. After three failures the driver gets a notice.

See [docs/schedule.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/schedule.md).
