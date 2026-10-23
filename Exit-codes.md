This page lists exit codes. The command's own line is the one to trust when it disagrees with a general code.

`agentcoop --help` prints:

```text
Exit codes: 1 error, 2 usage, 3 not set up, 4 no project, 5 roles paused, 6 settings file is not in the expected format.
```

| Code | When |
| --- | --- |
| 0 | The command finished. For `wait` and `watch`, 0 means the reply or the new mail arrived. |
| 1 | A normal error, including a confirmation that was cancelled or that timed out. |
| 2 | Bad usage, such as a missing flag or a wait outside 1 to 30 minutes. |
| 3 | Agent Co-op is not set up. Run `agentcoop setup`. |
| 4 | The folder is not inside a project, or the project could not be chosen. The message lists the projects you can use. |
| 5 | `projects.json` was changed by hand and role changes are paused. Also, added in 0.2.5, `watch` exits 5 when `bin/VERSION` changed: `Agent Co-op was updated to <version>. Run agentcoop watch again.` `check --strict` and `whoami --strict` also return 5 when the integrity hash does not match. |
| 6 | A settings file is not valid. The message names the file and the first problem. |

## wait

`agentcoop wait --for <id>` polls every 5 seconds.

* 0: a reply arrived. It prints the id and the subject.
* 3: the timeout passed. The default is 10 minutes. Fresh helper progress moves that deadline forward, up to 60 minutes. At the limit it says how long the helper has been working. With no progress it prints `No reply to <id> after <minutes> minutes...`.

## watch

`agentcoop watch` (no `stop` or `start`):

* 0: new mail. The last line is `Handle these, then run agentcoop watch again.`
* 3: timeout. The line is `No new messages. Run agentcoop watch again.` Default timeout is 10 minutes.
* 4: checking is stopped. The line is `The person stopped the co-op for <project>. Stop watching and tell them.`
* 5: added in 0.2.5. The installed version changed during the wait.

`agentcoop watch stop` and `agentcoop watch start` return 0. They print a `Sent to the project:` line.

An unexpected crash returns 1 and, unless `AGENTCOOP_DEBUG=1`, a line that names the error type and the issues page.
