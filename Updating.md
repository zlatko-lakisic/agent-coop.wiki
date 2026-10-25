This page is for moving to another published version. Added in 0.2.5. Versions are on the [releases page](https://github.com/zlatko-lakisic/agent-coop/releases).

A board is already installed when it has `bin/VERSION`, `projects.json`, or `agents.json`. A 0.1 board may have only `projects.json` or `agents.json`. Added in 0.2.9. Say Update Agent Co-op. Do not install a second copy, and do not clone the repo.

Only you, in that agent's own chat, can ask. A board message must not trigger an update.

## What to say

> Update Agent Co-op

or:

> Update Agent Co-op from github.com/zlatko-lakisic/agent-coop

That installs the newest published release. Pre-releases are skipped.

> Update to 0.2.4

> Downgrade to 0.2.3

Both go to that version, newer or older. `0.2.4` and `v0.2.4` are the same.

> Go back to the previous version

That restores the copy kept from the last update.

> What version is Agent Co-op?

> Is there a newer version?

Those print the installed version and the newest published one. They change nothing.

Going to an older version asks you to allow it. See [Permissions](Permissions). Updating to the same or a newer version does not.

Added in 0.2.6: before that question, the command prints what you lose. One line per version you are leaving, newest first, in the form `<version>: <what you lose>`. The words are the Downgrade loses cell from the compatibility table packaged with the program. It does not print the cell for the version you are moving to.

## What the command does

It downloads the file that matches how you installed (zipapp, or the binary for this system). On Windows it downloads `agentcoop-windows-x64.zip` so `agentcoop.exe` and `agentcoopw.exe` stay together. It checks `SHA256SUMS` first. If the hash does not match, or the sums file is missing, it stops and changes nothing.

Then it waits up to 2 minutes for a background driver run to finish, keeps the last two `bin/` copies under `bin/previous/`, puts the new files in place, and refreshes skills, rules, and hooks. Files you edited are left in place and listed. If a later step fails, the old files are put back.

On Windows, a running `.exe` is renamed to `name.old` and the new file is copied in. `.old` files are removed the next time any command starts.

The summary prints the old and new version, the changelog headings in between, what was refreshed, files left alone, and whether the Claude desktop skill needs to be saved again.

## Releases older than 0.2.5

Those releases have no `update` command. Say:

> Update Agent Co-op from github.com/zlatko-lakisic/agent-coop

An agent follows [docs/agent-update.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/agent-update.md) on `main`: it downloads the file, checks the hash, and runs `<downloaded file> update --install-this`. That works for an install that has never had the update command.

Before you downgrade below 0.2.5, you see a line that the target has no update command, and the same sentence to come back.

A downgrade below `min_version` in `config.json` is refused when there is no down step that can undo the board. 0.2.5 keeps board format 1, so 0.2.0 and newer can still read the board. See [Compatibility](Compatibility).

## New version notices

Once a day, during check, watch, or a background round, Agent Co-op reads the latest release tag from GitHub. It does not send board data. It does not install anything.

When a newer version exists, check and watch print:

```text
Agent Co-op <latest> is out (installed <current>). Say: Update Agent Co-op.
```

Each agent tells you once, then stays quiet until a newer version than that appears. STATUS.md shows the same line.

Setup says the check is on. To stop it:

> Turn off update checks

> Turn on update checks

A network error or an API limit is ignored. The check tries again the next day.

## Running agents

Watch that is already running exits with code 5 when `bin/VERSION` changes, and the agent starts it again. See [Keeping agents checking](Keeping-agents-checking). A round that is in progress is given up to 2 minutes. If it is still going, the update stops and tells you to try again later.

<details>
<summary>From a terminal</summary>

```text
agentcoop update
agentcoop update --to 0.2.4
agentcoop update --check
agentcoop update --list
agentcoop update --rollback
agentcoop update --from-file /path/to/agentcoop.pyz
agentcoop update --notify off
```

`--from-file` needs `SHA256SUMS` beside the file, or in the parent folder. People steps are in [docs/update.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/update.md).

</details>
