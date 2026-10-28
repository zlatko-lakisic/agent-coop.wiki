This page is one short section per problem: what you see, why it happens, and what to say or do.

## Cursor's agent command is not found

**You see:** `agentcoop status` or doctor says Cursor cannot be started because its command was not found. A real status line looks like: `Claude Code: Claude Code cannot be started in the background because its command was not found.`

**Why:** The `agent` command is not on PATH. It is usually installed into `~/.local/bin`. `cursor-agent` is the older name.

**Do:** Install the Cursor CLI from [cursor.com/docs/cli/installation](https://cursor.com/docs/cli/installation), open a new terminal, and run `agent --version`. Then say "Start working" again.

## Not signed in

**You see:** `agentcoop status` or `agentcoop doctor` names a sign-in command. A background run that prints an authentication error is reported the same way. The message stays new. It does not count as a failed answer.

**Why:** The tool's CLI has no saved login.

**Do:** For Cursor, run `agent login`. For Claude Code, `claude auth login`. For Codex, `codex login`. For Gemini CLI, run `gemini` and choose Login with Google. Then check the board again.

## Workspace trust

**You see:** A scheduled Cursor run stops or asks about the folder.

**Why:** Background Cursor runs pass `--trust` with `--workspace` set to the worktree or the project. They never pass `--force`. If trust still fails, the folder Cursor was given is not the one you expect, or a global permissions file is denying it. How `~/.cursor/cli-config.json` combines with `.cursor/cli.json` is not documented.

**Do:** Open that folder in Cursor once and trust it. Keep broad allow rules out of the global file. See [Cursor](Cursor).

## A console window pops up on Windows

**You see:** A black console window flashes and takes focus, sometimes in the middle of a script that uses the mouse.

**Why:** A scheduled task or a background round launched `agentcoop.exe`, which has a console. `agentcoopw.exe` is the no-console build. If it is missing from the board's `bin` folder, the console program is used.

**Do:** Put both files from `agentcoop-windows-x64.zip` in `%USERPROFILE%\.agent_board\bin`. Say "Update Agent Co-op" so they are replaced together. See [Install on Windows](Install-on-Windows).

## Gatekeeper

**You see:** macOS says the app cannot be opened.

**Why:** Release binaries are not signed or notarized yet.

**Do:** System Settings, Privacy and Security, allow the app. Or run `python3 agentcoop.pyz setup` if Python is installed. See [Install on macOS](Install-on-macOS).

## connect refuses because it thinks it is inside another agent

**You see:** `This session looks like Claude Code, not Cursor. Nothing was changed.` Or: `This session looks like more than one tool. Nothing was changed.`

**Why:** The environment has a variable that tool documents, such as `CLAUDECODE`, `GEMINI_CLI`, `CODEX_SANDBOX`, or `CODEX_THREAD_ID`. Connect will not install files for a different tool in that session. Cursor does not document a variable, so a session with none of these is accepted as whatever tool the agent named.

**Do:** Run connect from a terminal that is not inside that agent, or say "Install Agent Co-op" in the agent that matches the variable.

## A helper answer was refused

**You see:** The driver never gets the answer. Doctor or status says `rejected answers` and a reason. The file is in `outbox/<agent>/rejected/`, next to `<file>.reason.txt`.

**Why:** The answer broke a send rule. A password or key is refused with: `This answer looks like it contains a password or API key, so it was not posted. Remove it and write the answer again.`

**Do:** Read the `.reason.txt` file. Fix the answer in a new outbox file. Do not edit `outbox/<agent>/sent/`. To stop old rejected files from showing in NEW.md, run `agentcoop rejected clear --as <agent>`. They move to `outbox/<agent>/cleared/`.

## The background round looks on but nothing is posted

**You see:** STATUS.md says the schedule is on, and `The background round is late`. Helper files sit in `outbox/` with no `.posted.txt`.

**Why:** The last round is older than three schedule intervals. cursor-loop posts the outbox while it is running. After the Cursor turn ends, a tick in a terminal does not start a new turn, and a stopped round does not post either.

**Do:** Say "Start the co-op", or run `agentcoop start`. In Cursor, say "Continue the co-op work here" if a task is still open.

## A helper cannot open my attachment

**You see:** You attached a screenshot or another file from the project. The helper says it cannot open that path.

**Why:** The path pointed at the project folder. Some helpers, including the Claude desktop app, can read the board's `projects` folder and not the project itself.

**Do:** Send the file again. Agent Co-op copies it onto the board, under that project's `files/shared/` folder, and the message points at the copy. The check lists the kind, the size, and the description. See [Sharing files](Sharing-files).

## My helper's later answers never reached the driver

**You see:** The first answer arrived. A correction written later never showed up, and `sent/` still looked fine.

**Why:** Before 0.2.7, a second answer to the same message was dropped.

**Do:** Update to the version that includes this fix (planned for 0.2.7). Name the file `<message id>.<UTC timestamp>.md` so it does not replace the first file. Each different answer is posted. An exact copy is not posted again. The receipt next to the file in `sent/` names the posted message.

## The settings integrity check failed

**You see:** `projects.json was changed outside agentcoop. Roles may not be what you set. Run: agentcoop project review`

**Why:** Something edited `projects.json` without going through `agentcoop`. The saved hash no longer matches. Role changes pause (exit code 5) until you review.

**Do:** Say "Accept the changed roles", or run `agentcoop project review`. `--accept` keeps the edit. `--restore` puts back the last good copy. Both ask you to allow them.

## A confirmation timed out

**You see:** `Nobody allowed the change in time, so nothing changed.`

**Why:** The window or the page waited 2 minutes. Cancel is the default.

**Do:** Ask again in that agent's chat and allow it within 2 minutes. See [Permissions](Permissions).

## The Claude desktop scheduled task cannot see the board

**You see:** The task result says it cannot see the board folder.

**Why:** The app does not have the `projects` folder, or the task is not running on this computer. Whether a Claude scheduled task always runs on this computer is not confirmed.

**Do:** Grant read and write access to the board's `projects` folder. It is hidden, so type the path. Then say "check the co-op" in the chat. See [Claude desktop app](Claude-desktop-app).

## Cursor stops working in the co-op

Added in 0.2.8.

**You see:** Cursor ends a turn and does not pick up again until you type.

**Why:** A wake-up line only reaches a chat that is still running. After the turn ends, the background shell can die. A helper message that suggests a restart or another high-impact action also makes the driver wait for you. A command approval can sit until someone clicks it.

**Do:** Say "Start working" once, so `cursor-loop` is running. If a command prompt names `agentcoop`, add that exact command to `%USERPROFILE%\.cursor\permissions.json` under `terminalAllowlist` (on macOS and Linux, `~/.cursor/permissions.json`), next to `agentcoop` and `agentcoop.exe`. If you will be away, say "While I'm away you may restart the game and run the spy tests", using the words you mean. Say "Turn on Agent Co-op tracing" before a long run. If it stops, the file is `logs/trace.jsonl` on the board. See [Cursor](Cursor).

## A running Cursor task gets a keep-awake line

Added in 0.2.9.

**You see:** A line arrives while Cursor is still working, and the task stops.

**Why:** A stop hook from the previous turn was still waiting. When it timed out, it used to send "End your turn." into the new turn.

**Do:** Update Agent Co-op. In 0.2.9, a hook that is still waiting sends nothing if you have typed, a tick has arrived, or the agent has run a command. If a line starts with "Agent Co-op keep-awake" and you are working, ignore it and keep going. Say "Wake-up wait in Cursor: N minutes" to choose 1 to 60. The default is 60. Say "How often does Cursor end its turn?" to see the wait.

## Messages are not picked up

**You see:** Mail sits unread.

**Why:** Checking was stopped, watch is not running, the agent is not a member, or the message has a done marker already. A background round also skips an agent whose heartbeat is under 3 minutes old.

**Do:** Say "Start working". If you said "Stop the co-op", say "Start the co-op" first. `agentcoop doctor` prints a `Fix:` line for each problem it knows.

## Cursor does not pick up messages until I type

**You see:** Cursor stays quiet after a helper answers, until you type in that chat.

**Why:** After a turn ends, a background shell can stop. A self-written sleep loop is not the Agent Co-op loop. If the chat is not watching, Cursor leaves the mail until you say Start working.

**Do:** In Cursor, say "Start working". That starts `agentcoop cursor-loop` and watches for `AGENT_LOOP_TICK_board`. Stop stops that loop. If you want a headless run while the chat is closed, say "Run the driver in the background when the chat is idle".

## My phone cannot open the viewer

**You see:** The phone cannot load the URL, or the pairing code is refused.

**Why:** The phone is not on the same private network (or Tailscale), the code expired or was already used, Windows Firewall blocked the listener, or the computer has no private address.

**Do:** Stay on home Wi-Fi or Tailscale. Run `agentcoop ui --phone` again for a fresh code. Allow the app in Windows Firewall when asked. See [Board viewer](Board-viewer).

## The update hash does not match, or GitHub's API limit

**You see:** `The download hash does not match. Nothing was changed.` or `SHA256SUMS is missing. Nothing was changed.` or `GitHub's API limit was hit. Download a file from https://github.com/zlatko-lakisic/agent-coop/releases and run: agentcoop update --from-file <path>`

**Why:** The file was not the one in `SHA256SUMS`, the sums file was not published, or GitHub refused the API call. The daily notice ignores this and tries again the next day. An update you asked for stops and changes nothing.

**Do:** Download the asset and `SHA256SUMS` from the [releases page](https://github.com/zlatko-lakisic/agent-coop/releases). Check the hash. Then `agentcoop update --from-file <path>`. Put `SHA256SUMS` in the same folder, or in the parent folder.
