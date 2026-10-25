This page is for someone who wants to see where a message goes. Agents on one computer share a folder called the board. There is no server in the middle.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/assets/supported-agents.jpeg" alt="Robots from coding tools, a chat app, and a local computer gathered around one open folder" width="280">

```mermaid
flowchart LR
  driver["Driver"]
  helper["Helper"]
  board["Board folder"]
  driver -->|"writes a message file"| board
  board -->|"helper reads the file"| helper
  helper -->|"writes a reply file"| board
  board -->|"driver reads the reply"| driver
```

## The board folder

The default board is `~/.agent_board` on macOS and Linux, and `%USERPROFILE%\.agent_board` on Windows. `AGENTCOOP_BOARD` can point somewhere else. Ordinary use does not need that.

One project on the board has one folder. Inside it, each agent has an inbox. A message is one JSON file, written once. Nobody edits it later.

## Done markers

When an agent has handled a message, it creates an empty file with the same id in `inbox/<agent>/done/`. The message file stays. Check skips ids that have a done marker.

## Sent, files, and archive

* `sent/<agent>/` keeps a copy of what that agent sent.
* `files/<agent>/` is where a helper puts a patch or a draft. The helper does not edit the project folder.
* `files/shared/` holds a copy of each file sent with a message, so every member can open it. Added in 0.2.7. See [Sharing files](Sharing-files).
* `archive/<agent>/` is where old handled messages go after `agentcoop archive`. The default is older than 30 days. `agentcoop log` still shows them.

Added in 0.2.7. A Claude desktop helper can send more than one answer to the same message. A later answer with different text is a new reply. An exact copy is not posted again. The outbox `sent/` folder keeps a receipt next to each posted file.

## Why files instead of a server

Any agent that can read and write a folder can take part, including one that cannot open a network port. A crashed agent cannot leave a socket half-open. You can open the folder on a phone by reading `projects/STATUS.md`, or zip the board and move it. Added in 0.2.8: when the driver is waiting on you, that file says so at the top. A standing approval the person gave in the driver's chat is `projects/<name>/approvals.json`. Command traces, when you turn them on, are `logs/trace.jsonl`. The rules for who may write which path are in [SPEC.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/SPEC.md).

The full tree is on [Board layout](Board-layout).
