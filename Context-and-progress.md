This page is for the two documents the driver keeps so helpers do not have to rediscover the project. Added in 0.2.0.

## What the driver writes

Context is the standing description: what the project is, the current goal, where things are, how to build and test, conventions, and what not to do.

Progress is the short update: what is in progress, what is done, what is left, and where the driver is blocked.

Say:

> Show me the context

> Show me the progress

The driver writes them. A helper only reads them.

## When helpers read them

A helper reads the latest context before other work. Check tells it to. From a temporary board:

```text
Project context: updated 2026-10-23T00:08:36Z. Read it first: agentcoop context show --as claude_code
```

If there is no context, the helper asks once with type `context_request`. The driver answers by writing the context. The helper does not ask again while that request is open.

The Claude desktop app uses `NEED CONTEXT:` as the first line of an outbox answer when it needs more background. See [Claude desktop app](Claude-desktop-app).

While the driver works, it keeps progress current and asks a helper when it is stuck. A progress write prints:

```text
Sent to the project: Progress. The first page.
```

## Versions

Each write adds a new file. Nothing is edited in place. Names look like `20261023T000836Z_cursor.md`.

```text
$ agentcoop context list --project demo
20261023T000836Z_cursor.md  2026-10-23T00:08:36Z  cursor  32 bytes

$ agentcoop progress list --as cursor --project demo
20261023T000837Z_cursor.md  2026-10-23T00:08:37Z  34 bytes
```

`context show` and `progress show` print the latest. Pass a version name to print an older one.

## Done means verified

Added in 0.2.9. The last update uses `Status: done` or `Status: review` and includes Asked, Claims, Not verified, Surprises, and Risks. `agentcoop progress template --done` prints a blank report. Status: done names the reviewed progress file on a line `Task:`.

Put `Status:` and `Now:` at the top of a progress file, before any heading. Planned for 0.2.10: STATUS.md says `idle, turn ended` when the Cursor stop hook has seen the turn end and the task is still working or blocked. A quiet progress file alone does not say that. NEW.md adds `Driver progress unchanged for N min during a task.` If Last round is older than three schedule intervals, STATUS.md says the background round is late. Say "Start the co-op", or run `agentcoop start`.

The fingerprint of the project files is taken when the project is added and when a task is closed, not on a progress update. A commit after that still counts as a change. One approval covers that task only, while the fingerprint still matches. An empty progress update is refused.

When review applies, Status done waits for a helper's approval. Say "Continue the co-op work here" in a new driver chat to read the context, the latest progress, open reviews, and open requests. Finished parts stay finished.

See [Done means verified](Done-means-verified).

The templates and the byte limits are in [docs/context.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/context.md) and [docs/progress.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/progress.md). Defaults are on [Settings files](Settings-files).
