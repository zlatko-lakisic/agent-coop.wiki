This page lists the keys in the three settings files. Do not edit them by hand. If `projects.json` is edited by hand, see [Projects](Projects).

## projects.json

| Key | Meaning |
| --- | --- |
| `version` | File shape. Must be `1`. |
| `projects` | One object per project. The name is the key. |
| `path` | Absolute path of the project folder. |
| `driver` | Agent name of the driver. |
| `helpers` | Object of agent name to a short note. |
| `created` | UTC time the project was added. |
| `installed` | List of files Agent Co-op wrote for this project. Each entry has a `path`. |
| `driver_shell_allow` | Optional. Command names a scheduled Cursor driver may run, besides `git` and `agentcoop`. |
| `roles_history` | Optional. List of role changes. |
| `notices` | Optional. List of text notes for the driver. |

## agents.json

| Key | Meaning |
| --- | --- |
| `version` | Must be `1`. |
| `agents` | One object per agent. The name is the key. |
| `tool` | Tool key, such as `cursor` or `claude-code`. |
| `display` | Name shown to you, such as `Cursor`. |
| `installed` | Optional. Files written for this agent. |
| `model` | Optional. Model name. |
| `cli_path` | Optional. Path to that agent's command. |
| `runner` | Optional. Object with `api`, `host`, and `model` for a local model. |

## config.json

| Key | Default | Meaning |
| --- | --- | --- |
| `version` | `1` | File shape. |
| `allowed_roots` | `[]` | Extra folders attachments may live in. |
| `body_limit_bytes` | `16384` | Max message body. |
| `context_limit_bytes` | `65536` | Max context document. |
| `progress_limit_bytes` | `16384` | Max progress document. |
| `progress_every_minutes` | `15` | How often a driver is reminded to update progress. |
| `max_runs_per_day` | `48` | Cap on background starts per agent. |
| `run_timeout_minutes` | `15` | Cap on one background run. |
| `auto_branch` | `agentcoop/auto` | Branch used by a scheduled driver. |
| `launcher` |  | Python used to run the zipapp, when that is how you installed. |
| `path_changes` |  | PATH edits setup made, so uninstall can undo them. |
| `board_format` | `1` | Board format. Added in 0.2.5. Missing means 1. |
| `min_version` | `0.2.0` | Oldest version that can read this board. Added in 0.2.5. |
| `update_check` | `true` | Daily new-version notice. Added in 0.2.5. `false` turns it off. |
| `cursor_hook_timeout_seconds` | `3600` | How long an idle Cursor stop hook waits, in seconds. Added in 0.2.8. The default became 3600 in 0.2.9. Missing means 3600. The longest value is 3600. On update, a saved 600 becomes 3600 unless you set the wait. |
| `cursor_hook_timeout_user_set` |  | `true` after you choose the wait. Added in 0.2.9. Missing means you did not set it, so a saved 600 can move to 3600 on update. |
| `share_max_mb` | `200` | Largest file copied without asking you. Added in 0.2.7. Missing means 200. |
| `share_keep_days` | `30` | Days to keep a shared file after its conversation is archived. Added in 0.2.7. Missing means 30. |
| `share_hard_max_mb` | `4096` | Largest file even you can allow. Added in 0.2.7. Missing means 4096. |
| `share_warn_total_gb` | `10` | Warn when one project's shared files pass this size. Nothing is deleted. Added in 0.2.7. Missing means 10. |

Unknown keys are ignored, so an older version still opens the board. The share settings are optional. A board that does not have them uses these defaults.
