A task counts as done when the report accounts for the work, and, when review is on, a helper has approved it. Added in 0.2.9.

Say, in the driver's chat:

> Review my work before it counts as done

> Review everything

> Turn off review

> Mark it done anyway

> Continue the co-op work here

Versions are listed on the [releases page](https://github.com/zlatko-lakisic/agent-coop/releases).

## The done report

The last progress update uses `Status: done` or `Status: review`. It has five sections: Asked, Claims, Not verified, Surprises, and Risks.

Each Asked line is copied from the request and starts with `done`, `partly`, `not done`, or `deferred`. Each claim has `Evidence:`. A claim with no evidence belongs under Not verified. Not verified cannot say None while something was only partly done, not done, or deferred.

The check is about that shape. It cannot tell whether the evidence is true. That is what review is for.

Print a blank report:

<details>
<summary>Terminal</summary>

```text
$ agentcoop progress template --done --as cursor --project demo
Status: done
Now:

Task: <the reviewed progress file, on Status: done>

## Asked
- done: <copy one requested item>
- partly: <copy one requested item>. Missing: <what is left>
- not done: <copy one requested item>. Why: <why>
- deferred: <copy one requested item>. Why: <why>. Where: <where it went>

## Claims
- <what works>. Evidence: <test name and result, command output, trace line, file path, or link>

## Not verified
None

## Surprises
None

## Risks
None
```

</details>

A helper that states a fact ends with two lines: `How I know:` and `Not checked:`.

## Review before it counts as done

The project setting is `off`, `changes`, or `always`.

When a helper's profile has the tag `review`, and you have not chosen a setting, the mode is `changes`. Otherwise it is `off`. A helper note that says "reviews" does not turn this on. The tag does.

The fingerprint is taken when the project is added and when a task is closed. It is not taken on a progress update. One SHA-256 is stored for each project file. A file is read again only when its size or modified time changed. `.git`, folders named in `.gitignore`, common build and dependency folders, and Agent Co-op's own installed files are left out. A git repository and any other folder use the same check. `changes` applies when the current fingerprint differs from the last closed one. A commit does not hide that.

From a temporary board, after tagging the helper `review`:

```text
default review mode: changes
$ agentcoop review mode changes --as cursor --project demo
Review is on when project files change.
```

When review applies, the driver posts the report with `Status: review` and sends a review request. The request lists files added, changed, and deleted, with the text of changed files that fit the share limit, and a git diff when there is one. Those files are shared, so the Claude desktop app can open them.

The helper answers with one verdict:

* `approve`
* `changes`, with what is wrong or missing
* `cannot_verify`, with the evidence that is missing

On `changes` or `cannot_verify`, the driver fixes the report and asks again. It may disagree, and the reviewer answers that reply. On `approve`, the driver posts `Status: done` with a line `Task: <the reviewed progress file>`. That approval covers only that task, and only while the fingerprint still matches. A later task, or any edit after the approval, needs a new review. Turning review off asks you to type the word review. A message on the board cannot do that, and it cannot write an approval that counts. An empty progress update is not saved.

The reviewer checks each claim against its evidence, every Asked item against the diff, that every surprise is explained, and that each risk is acceptable. "Cannot verify" is a good answer. Do not approve to be agreeable.

## Your override

In the driver's chat, say "Mark it done anyway". That runs `agentcoop review override` and asks you to type the word review. The done report must include `Override: the person marked this done anyway.`

A message on the board cannot do this.

## A new chat

Say "Continue the co-op work here" in a new driver chat. That runs `agentcoop resume`. It reads the context, the latest progress, open reviews, and open requests. Finished parts stay finished.

From a temporary board:

```text
$ agentcoop resume --as cursor --project demo
Continue the co-op work here.
Do not redo parts already marked done.

Progress: 20261027T173019Z_cursor.md
Status: review
Now: Finish the note.
Open review: 20261027T173019Z_cursor.md with claude_code.
Open: Review
```

The progress body is included. The sample above keeps the first and last lines.

If edits start failing, the chat is very long, or the driver loses track, it commits what it has when the project uses git, writes progress with what is done and what is next, updates the context, and tells you in one line to continue in a new chat.

Break a large request into parts. Review each part before starting the next.

## What you see afterwards

Each verdict is one file under `projects/<name>/reviews/`, written once. `agentcoop status` and STATUS.md show the last 20. From the same temporary board, after a verdict of `changes` that said `Refuted: 1`:

```text
cursor: 0 of 1 reviews passed first time. 1 claims refuted, 0 skipped item in the last 1.
Open review: 20261027T173019Z_cursor.md with claude_code.
```

Grade the review with the same grade command you use for any helper answer. See [Working with several helpers](Working-with-several-helpers).

See [Context and progress](Context-and-progress), [Roles](Roles), and [Claude desktop app](Claude-desktop-app).
