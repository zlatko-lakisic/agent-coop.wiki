This page is for adding, removing, and checking projects. The list lives in `projects.json` on the board.

## What to say

Create a project as yourself:

> You are the driver for this project

Join or leave as yourself:

> Join this project

> Leave this project

These ask you to allow the change, because they affect someone else:

> Make claude_code the driver

> Add cursor as a helper

> Remove claude_code from this project

> Remove this project

> Accept the changed roles

See [Permissions](Permissions).

## projects.json

One object per project: folder path, driver, helpers and their notes, when it was created, and the files Agent Co-op installed. Optional keys cover allowed driver shell commands, role history, and notices. Keys are listed on [Settings files](Settings-files).

## Changing the driver

`agentcoop project driver <project> <agent>` asks you to allow it, unless you are at a terminal and pass `--yes` yourself. An agent must not pass `--yes`.

## project review

`projects.json` is hashed. The hash is `.state/projects.sha256`. If the file is edited by hand, check and doctor say:

```text
projects.json was changed outside agentcoop. Roles may not be what you set. Run: agentcoop project review
```

Role changes pause until you review. `agentcoop project review` shows the difference. `--accept` keeps the hand edit. `--restore` puts back the last good copy. Both ask you to allow them.

A settings file that is not valid JSON, or that fails the shape check, stops the command. The message names the file and the first problem, and tells you to run `agentcoop doctor`. Exit code 6. See [Exit codes](Exit-codes).

<details>
<summary>From a terminal</summary>

```text
agentcoop project list
agentcoop project show demo
agentcoop project review demo
agentcoop project repair demo
```

`repair` reinstalls missing project files. It does not overwrite a file you changed.

</details>
