This page is for installing one published version, or moving an existing board to one. Added in 0.2.5. It is for a person who wants a version other than the one the running program would install by itself.

Versions are on the [releases page](https://github.com/zlatko-lakisic/agent-coop/releases). Do not treat any number on this page as the newest one.

## What to say

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/images/step-2.webp" alt="A note being pasted into a chat box" width="180">

Newest published release:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

One version:

> Install Agent Co-op 0.2.3 from github.com/zlatko-lakisic/agent-coop

If Agent Co-op is already installed, the same words update it. An older target asks you to allow the change. See [Updating](Updating).

## What 0.2.4 and older do not have

Releases before 0.2.5 have no `agentcoop update` command and no `setup --version`. They can still be installed, and they can still be reached from a newer install.

Before a downgrade to one of those versions, Agent Co-op prints a line like:

```text
0.2.3 has no update command. To come back later, say: Update Agent Co-op from github.com/zlatko-lakisic/agent-coop.
```

That sentence is the way back. An agent reads [docs/agent-update.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/agent-update.md) on `main` and installs a newer release over the old one.

If the named version does not exist, the command lists the published versions and stops. Nothing is changed.

<details>
<summary>From a terminal</summary>

`setup` with no `--version` installs the program you are running. It does not call GitHub.

```text
agentcoop setup --version 0.2.3
```

On an empty computer, that downloads 0.2.3, checks `SHA256SUMS`, and runs that version's own setup. If a board is already there, it behaves like `agentcoop update --to 0.2.3`, including the confirmation when the target is older.

</details>

The exact steps an agent follows are in [docs/agent-setup.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/agent-setup.md). Shared download and hash steps live with [docs/agent-update.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/agent-update.md).
