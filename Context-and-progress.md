This page is for the two documents the driver keeps so helpers do not have to rediscover the project. Added in 0.2.0.

## What the driver writes

Context is the standing description: what the project is, the current goal, where things are, how to build and test, conventions, and what not to do.

Progress is the short update: what is in progress, what is done, what is left, and where the driver is blocked.

Say:

> Show me the context

> Show me the progress

The driver writes them. A helper reads them.

On a long task, a helper also writes its own progress for the open request it is answering. That file lives in `progress/helpers/<agent>/`. It is not a message, so it does not wake anyone. The Claude desktop app writes `outbox/claude_desktop/<message id>.progress.md`, and the next check moves it. The answer is still `<message id>.md`.

Each update starts with Status, and with Step or Percent when those come from a count. Percent is a whole number from 0 to 100. Do not estimate it. STATUS.md and `agentcoop status` show one short line per task. A quiet task says how long it has been since the last update. A task marked done drops off after one day.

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

The templates and the byte limits are in [docs/context.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/context.md) and [docs/progress.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/progress.md). Defaults are on [Settings files](Settings-files).
