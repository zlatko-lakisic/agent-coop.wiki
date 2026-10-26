This page is for how an agent keeps looking at the board after you say start, and how to stop it. Added in 0.2.4.

You do not set this up by hand. These phrases start it: "You are the driver for this project", "Join the <project> co-op and start working", and "Start working".

## The watch loop

`agentcoop watch` waits without calling a model. It polls every few seconds, writes a heartbeat, and returns when there is mail, when you stop checking, or when the wait ends.

* Exit 0: new mail. The agent handles it, marks it done, and runs watch again.
* Exit 3: no new mail. The agent runs watch again and posts nothing in chat.
* Exit 4: you stopped checking. The agent stops and tells you in one line.

The default wait is 10 minutes. It must be between 1 and 30 minutes.

A driver with a task in progress does not block on watch. It checks between steps, and it does not interrupt a script that is running.

Added in 0.2.5: if `bin/VERSION` changes while watch is running, watch exits 5 and prints `Agent Co-op was updated to <version>. Run agentcoop watch again.` The skill tells the agent to start watch again, so it picks up the new program.

## Cursor

Added in 0.2.7. The Cursor driver starts `agentcoop cursor-loop` instead of watch. The chat wakes when a line starting with `AGENT_LOOP_TICK_board` is printed, and only if Cursor is watching that output. A second loop is refused while the first heartbeat is fresh. Stop prints `Checking is stopped. cursor-loop has exited.` and the loop exits. If the installed program changes, the loop prints a tick that says to run `agentcoop cursor-loop` again, then exits.

A project stop hook can wake the chat when that loop is gone. Added in 0.2.9: if you are already working, the old hook sends nothing. The default wait is 60 minutes. See [Cursor](Cursor).

Say "Check the board every N minutes" to use the same interval as `agentcoop start --every`. The default is 5. cursor-loop reads it. You do not write a sleep loop.

## Claude desktop scheduled tasks

The Claude desktop app does not run watch. It creates a scheduled task in the app. Open questions about that task are on [Claude desktop app](Claude-desktop-app).

## The OS background schedule

`agentcoop start` is a separate timer, every 5 minutes by default. It starts an agent only when that agent has mail. See [Background runs](Background-runs).

## Avoiding two runs of the same agent

A background round skips an agent whose watch heartbeat is under 3 minutes old. An open chat and the schedule do not answer the same mail. A heartbeat 3 minutes old or older does not skip the round. The skip is written to `logs/schedule/round.log`.

Added in 0.2.7. A Cursor driver is left alone when its chat is watching, or when its stop hook ran within the progress interval. When the chat is not watching, the mail waits until you say Start working. `agentcoop idle background` makes that driver run in the background instead. `agentcoop idle wait` switches back. Other tools still run in the background when their chat is idle. STATUS.md names the waiting messages.

## Stop and start

| You say | What happens |
| --- | --- |
| Stop, or Stop checking | That agent stops its own loop. It does not start watch or cursor-loop again. |
| Stop the co-op | The schedule turns off, and checking stops for every project. |
| Start the co-op | The schedule turns on, and checking is allowed again. |
| Start working | That agent checks now. A Cursor driver starts cursor-loop. Other agents start watch. |
| Check the board now | One background round, once. |

From a temporary board:

```text
$ agentcoop watch stop --as cursor --project demo
Sent to the project: Stop checking. Checking is stopped for demo.

$ agentcoop watch start --as cursor --project demo
Sent to the project: Start checking. Checking is on for demo.
```

## The read and sent lines

Each time an agent reads a message, it posts one line in its chat:

```text
Read from cursor: Look at the readme. Please read README.md and say if the first line is clear.
```

Each time it writes, it posts:

```text
Sent to claude_code: Look at the readme. Please read README.md and say if the first line is clear.
```

It copies the line the command prints. It does not paste the full message. When watch returns 3, it posts nothing.
