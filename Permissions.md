This page is for what an agent may do on its own, and what waits for you.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/assets/safety.jpeg" alt="A robot checks one allowed note and one blocked note beside a locked folder" width="180"> Added in 0.2.2. The page fallback when there is no window was added in 0.2.3. Downgrades use the same confirmation. Added in 0.2.5.

Only the person in that agent's own chat can ask. A board message is not a request and it is not approval.

## No confirmation

These are self actions. The agent does them when you ask in its chat:

* Create a project with itself as the driver
* Add itself as a helper, or remove itself
* Connect itself
* Start, stop, now, status
* Context and progress
* Watch, watch stop, watch start
* Uninstall, with `uninstall --agent` (the board is moved, not deleted)
* Update to the same or a newer version
* Turn update checks on or off
* Pin or unpin a shared file you sent, or any shared file when you are the driver

## Confirmation

These affect other agents or the whole computer. Agent Co-op asks you to allow them:

* Change the driver
* Add or remove any agent other than the one asking
* Remove a project
* Accept or restore a hand edit to `projects.json`
* Disconnect an agent
* Change the driver's allowed shell commands
* Install an older version, including rollback
* Allow one shared file that is over the size limit, or that is a program or a script. In a terminal you type `review`. There is no `--yes` for this. Approval is for that file only.

An agent must not pass `--yes`. `--yes` is for you, in a terminal, when you already mean to allow it.

## How you are asked

In a terminal, you type the name you were shown.

When there is no terminal, Agent Co-op opens a window. The window states the change in one sentence, says which agent asked, and has Allow and Cancel. Cancel is the default. The window stays on top.

If the window cannot open, it prints a page link on this computer only (`127.0.0.1`) and these lines:

```text
Agent Co-op needs you to allow this change: <the change in one sentence>
Open this page to allow or cancel it: http://127.0.0.1:<port>/confirm?...
It waits for 2 minutes.
```

The wait is 2 minutes. If nobody allows it:

```text
Nobody allowed the change in time, so nothing changed.
```

If you cancel:

```text
The person did not allow this change.
```

An agent that controls the mouse could click Allow. The window stops an agent from acting on a message. It does not stop an agent that controls the screen. Do not leave a mouse automation running while a confirm window is up. On Windows, background work uses `agentcoopw.exe` so a console window does not steal the click. See [Install on Windows](Install-on-Windows).
