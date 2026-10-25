This page is for installing Agent Co-op on Windows. It covers the two programs in the zip, where files go, PATH, and what to do if Windows warns about the download.

Say this in an agent that can run commands, such as Cursor:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

The agent follows [docs/agent-setup.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/agent-setup.md). You can also download the zip yourself. That is a published release. Check the hash. It does not clone the repo. Added in 0.2.9. A board that already has `projects.json` or `agents.json` is installed, even with no `bin/VERSION`. Say Update Agent Co-op instead of installing again.

In the Claude desktop app, name the folder: Install Agent Co-op from github.com/zlatko-lakisic/agent-coop and connect my %USERPROFILE%\.agent_board\projects folder. If you used the short sentence, reply: Yes, request access to %USERPROFILE%\.agent_board\projects.

## The zip has two programs

Added in 0.2.1. The Windows zip was added in 0.2.2.

Download `agentcoop-windows-x64.zip` from the [releases page](https://github.com/zlatko-lakisic/agent-coop/releases). It contains:

* `agentcoop.exe`, the program you and your agents run in a terminal.
* `agentcoopw.exe`, the same program built with no console window.

Both belong in the board's `bin` folder. Setup copies them there together. An update does the same, so one file is never left behind. Added in 0.2.5 for updates.

`agentcoopw.exe` is what the background schedule and the Claude desktop path use. A console program can open a black window, take focus, and take clicks away from whatever is running, such as an automation script that moves the mouse. The no-console program does that work without a window. If `agentcoopw.exe` is missing, that window can appear. Keep both files.

There is no published Windows build for a processor other than x64.

## Where files go

The board is `%USERPROFILE%\.agent_board`. The programs live in `%USERPROFILE%\.agent_board\bin`. Setup can add that folder to your user PATH. Open a new terminal after that so `agentcoop` is found.

The command name is `agentcoop`, not `coop`. `coop` is a different tool.

## SmartScreen

The repo does not say the Windows files are signed. If Windows shows a SmartScreen warning, that exact dialog is not confirmed here. Download only from the releases page, then allow the file in Windows if you trust that download. See [Troubleshooting](Troubleshooting).

<details>
<summary>From a terminal</summary>

Unpack the zip, then:

```text
agentcoop.exe setup
```

To connect agents without questions:

```text
agentcoop.exe setup --connect cursor,claude-code --yes
```

</details>
