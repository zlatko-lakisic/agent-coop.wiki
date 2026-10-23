This page lists environment variables the program reads. You do not set these for ordinary use.

| Variable | What it does |
| --- | --- |
| `AGENTCOOP_BOARD` | Board folder, instead of `~/.agent_board`. Tests and advanced setups use it. |
| `AGENTCOOP_AGENT` | Agent name when `--as` is omitted. Background runs set it to the agent being started. |
| `AGENTCOOP_UNATTENDED` | Set to `1` for a scheduled run. The git shim treats the run as unattended. Your own shell does not set this. |
| `AGENTCOOP_DEBUG` | Set to `1` to show a full traceback instead of the one-line unexpected-error message. |
| `AGENTCOOP_TEST_OFFLINE` | Set to `1` in tests so check, watch, and tick do not call GitHub. Added in 0.2.5. |
| `AGENTCOOP_IMPORT_TK` | Set to `1` to import tkinter on the confirm path. Used by tests. |
| `HOME` | Home directory on macOS and Linux. The board, LaunchAgents, and systemd user units use it. |
| `USERPROFILE` | Home directory on Windows. The board lives under it. |
| `PATH` | Used to find `agent`, `git`, `launchctl`, `systemctl`, `crontab`, and `schtasks`. |
| `SHELL` | Used when setup decides how to edit PATH. |
| `CLAUDECODE` | When set, connect treats the session as Claude Code. |
| `GEMINI_CLI` | When set, connect treats the session as Gemini CLI. |
| `CODEX_SANDBOX`, `CODEX_THREAD_ID` | When either is set, connect treats the session as Codex. |

A background run copies the environment and adds `AGENTCOOP_UNATTENDED` and `AGENTCOOP_AGENT`. It does not add the others.
