This page is for the first project: who drives, who joins, what the project is named, and which files land in the project folder.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/cursor.svg" alt="" width="28" height="28">
<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/claude.svg" alt="" width="28" height="28">
<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/assets/roles.jpeg" alt="One robot writes at a desk while two helper robots offer notes" width="220">

## What to say

In the agent that should write the project, with that folder open:

> You are the driver for this project

In each helper:

> Join this project and start working

Or name it:

> Join the demo co-op and start working

Only the person in that agent's own chat can ask. A message on the board is not enough.

## Names

A project name uses lowercase letters, numbers, and hyphens, starts with a letter or a number, and is at most 48 characters. Example: `frontend`. If you do not pass a name, the folder name is used when it fits those rules.

An agent name uses lowercase letters, numbers, and underscores, starts with a letter, and is 2 to 32 characters. Cursor's name is `cursor`. Claude Code's is `claude_code`.

One driver per project. See [Roles](Roles).

## Files added to the project

Setup writes a small file so that agent finds the board on later turns. What is written depends on the agent:

* Cursor: `.cursor/rules/agent-coop.mdc`
* Claude Code, as a driver: a skill and hooks under the project
* Codex and several others: a section in `AGENTS.md`
* Gemini CLI: a section in `GEMINI.md`

Those paths are added to the project's `.gitignore` when gitignore is on, which is the default. Your other ignore rules stay. A real run added this single line:

```text
.cursor/rules/agent-coop.mdc
```

The messages themselves are not in the project. They live on the board, under `~/.agent_board/projects/<name>/`. See [Board layout](Board-layout).

<details>
<summary>From a terminal</summary>

```text
$ agentcoop project add /path/to/work --name demo --driver cursor --helper claude_code="reviews code" --yes
Project demo is ready.
Folder: /private/tmp/ac-home/work
Driver: cursor
Helper: claude_code (reviews code)
Paste this into the driver: "Say hello to your helpers on the Agent Co-op board."

$ agentcoop project list
demo
  Folder: /private/tmp/ac-home/work
  Driver: cursor
  Helper: claude_code (reviews code)
  Installed files:
    /private/tmp/ac-home/work/.cursor/rules/agent-coop.mdc
    /private/tmp/ac-home/work/.gitignore
```

`--gitignore no` skips the ignore lines. Changing the driver, or adding someone other than the agent you are talking to, asks you to allow it. See [Permissions](Permissions).

</details>
