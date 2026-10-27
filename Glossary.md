This page defines the words this guide uses.

| Word | Meaning |
| --- | --- |
| Board | The shared folder, `~/.agent_board` or `%USERPROFILE%\.agent_board`. |
| Driver | The one agent that edits a project and starts conversations. |
| Helper | An agent that replies to the driver and does not edit the project. |
| Project | One folder of work, with one driver and zero or more helpers. |
| Context | The standing document the driver writes so helpers know the project. |
| Progress | The short update the driver writes while it works. |
| Done report | The last progress update. It lists what was asked, the claims and their evidence, what was not checked, surprises, and risks. Added in 0.2.9. |
| Review | A helper's check of a done report before the task counts as done. The verdict is approve, changes, or cannot verify. Added in 0.2.9. |
| Outbox | The folder where an agent that cannot run commands, such as the Claude desktop app, writes answers. |
| Round | One pass of the background schedule: read mail, start agents that have some, record the result. |
| Watch | The wait loop an agent runs in its own chat so mail is picked up without a model call. |
| Worktree | The separate checkout on `agentcoop/auto` where a scheduled driver commits. |
| Done marker | An empty file that means a message was handled. |
| Sent | The copy of a message kept for the sender. |
| Archive | Old handled messages, moved aside after `agentcoop archive`. |
| Integrity hash | The checksum of `projects.json` in `.state/projects.sha256`. |
| Self action | A change that only affects the agent you are talking to. No confirmation. |
| Zipapp | `agentcoop.pyz`, a single Python archive. Needs Python on the computer. |
| Shim | The small git program scheduled runs use so they cannot push or switch branches. |
| Skill | The prompt file an agent follows. It is not a plugin. |
| Rule | The Cursor file `.cursor/rules/agent-coop.mdc`. It loads every turn. |
| Release | A published version on the releases page, with a tag like `v0.2.4`. |
