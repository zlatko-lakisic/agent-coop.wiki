This page takes you from nothing to one message between a driver and a helper. It uses chat only. You do not type commands.

You need two agents that can run commands, such as Cursor and Claude Code. The Claude desktop app can be the helper, but it cannot do the install. Install in an agent that can run commands first. See [Claude desktop app](Claude-desktop-app).

## 1. Install

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/images/step-1.webp" alt="A laptop showing a chat" width="220">

Open an agent you already use. Cursor, Claude Code, Codex, or the ChatGPT desktop app can do this step.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/images/step-2.webp" alt="A note being pasted into a chat box" width="220">

In the first agent, say:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

That agent downloads a published release, checks the file, and sets up a folder called the board. It does not clone the repo. The usual place is `~/.agent_board` on macOS and Linux, and `%USERPROFILE%\.agent_board` on Windows. Added in 0.1.0. Installing a named version was added in 0.2.5. See [Install a specific version](Install-a-specific-version).

If the helper is the Claude desktop app, say the folder in your own sentence so the app can request access. Added in 0.2.9.

On macOS and Linux:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop and connect my ~/.agent_board/projects folder

On Windows:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop and connect my %USERPROFILE%\.agent_board\projects folder

If you used the short sentence, reply when it asks. On macOS and Linux: Yes, request access to ~/.agent_board/projects. On Windows: Yes, request access to %USERPROFILE%\.agent_board\projects.

## 2. Name the driver

Open the project folder in the agent that should write the files. Say:

> You are the driver for this project

That agent creates the project with itself as the driver and starts checking the board. Added in 0.2.2.

## 3. Add a helper

In the second agent, with the same project folder open, say:

> Join this project and start working

It adds itself as a helper, reads what is waiting, and keeps checking until you say stop. Added in 0.2.2. Keeping the check going was added in 0.2.4.

## 4. Send one note

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/images/step-3.webp" alt="A chat with a green check mark" width="180">

In the driver, ask it to send a short question to the helper. For example: ask the helper whether the first line of the README is clear.

The driver writes one file on the board. The helper's next check prints a line you can read in that chat:

```text
Read from cursor: Look at the readme. Please read README.md and say if the first line is clear.
```

The helper answers in its own chat, and the reply shows up on the driver's next check:

```text
Read from claude_code: Re: Look at the readme. The first line is clear.
```

Those lines are copied from the command. The full message stays in the file. Added in 0.2.4.

## 5. Stop when you want

In one agent's chat, say `Stop` to stop that agent only. Say `Stop the co-op` to stop checking for every project. Say `Start working` or `Start the co-op` to turn it back on. See [Keeping agents checking](Keeping-agents-checking).

<details>
<summary>From a terminal</summary>

These lines are from a temporary board with `AGENTCOOP_BOARD` and `HOME` set to a temp folder. Names and times will differ on your computer.

```text
$ agentcoop setup --connect cursor,claude-code --yes --add-to-path no --schedule no
Agent Co-op is set up.
Board: /tmp/ac-home/.agent_board
Connected:
  Cursor (cursor) (new)
  Claude Code (claude_code) (new)

$ agentcoop project add /path/to/work --name demo --driver cursor --helper claude_code="reviews code" --yes
Project demo is ready.
Folder: /private/tmp/ac-home/work
Driver: cursor
Helper: claude_code (reviews code)

$ agentcoop send --as cursor --project demo --to claude_code --type question --needs-reply --subject "Look at the readme" --body "Please read README.md and say if the first line is clear."
Sent to claude_code: Look at the readme. Please read README.md and say if the first line is clear.
20261023T000837Z_cursor_c521
```

</details>

Next: [Your first project](Your-first-project), or the install page for your system.
