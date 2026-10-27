This page is for reading which versions can still open a board, and what a downgrade loses. The table is the source of truth. This page does not copy it.

The table is [COMPATIBILITY.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/COMPATIBILITY.md). One row per published version, newest first, plus an `Unreleased` row at the top.

## How to read a row

* **Version** and **Date** name the release.
* **Message format** is the `v` field in a message file.
* **Spec** is the spec version that release followed.
* **Board format** is `board_format` in `config.json`. Everything before that key existed is format 1.
* **Oldest reader** is the oldest Agent Co-op that can still read a board this version writes.
* **Board changes** and **Settings changes** say what was added. `None` means an older version can ignore it.
* **Downgrade loses** is the plain description of what stops working if you go back one version.
* **Desktop skill** is `Changed` when you need to save the Claude desktop skill again, or `Same` when you do not.
* **Upgrade from** is the oldest version that can move straight to this one.

Added in 0.2.6. When you go down, `agentcoop update` prints the Downgrade loses cell for the version you are leaving and for each version in between. The words come from the copy of the table packaged with the program. It then asks you to type the version. A target older than `min_version` is refused when no down step can undo the board. The message is `This board needs Agent Co-op <version> or newer. <target> cannot read it.`

## What a downgrade loses

Read the cell. Do not assume it is nothing. A feature that older versions ignore is safe to leave on the board. A feature they cannot read is refused, unless a down step undoes it first.

0.2.5 keeps board format 1. The new settings keys are optional. Releases 0.2.0 through 0.2.4 ignore unknown keys and ignore files they do not open, including `watchers/`, `watch.json`, and `update-check.json`. Those files stay on the board after a downgrade.

See [Updating](Updating).

Added in 0.2.9. A review message is a type older programs do not know, so they treat it as out of protocol and review before done stops. They ignore the review setting and the review files. Read the 0.2.9 row for the full cell.
