One project has one driver and any number of helpers. The driver writes the files. Helpers answer, and one of them can check the work before it counts as done. Added in 0.2.9 for that check. Grades and second opinions were added in 0.2.8.

Say:

> What are my helpers good at?

> How are my helpers doing?

> Get a second opinion from <helper>

> Review my work before it counts as done

## Who does what

The driver picks a helper for a question. A helper replies only to the driver. Helpers do not message each other.

Tag a helper `review` when that helper should check finished work. The command asks you to allow a change to someone else's profile. From a temporary board, after the tag is saved, the review mode is `changes` until you set it:

```text
claude_code: tags review. can no abilities listed. cost not set.
default review mode: changes
```

Say "Review everything" for every finished task, or "Turn off review" to stop the wait. The details are on [Done means verified](Done-means-verified).

## Two scores

You grade a helper's answer, including a review, with the grade command. That score is the helper's.

A review also scores the driver: how many claims were refuted, how many asked items were skipped or only partly done, how many surprises were not explained, and how many reviews passed the first time. STATUS.md shows one line, for example:

```text
cursor: 0 of 1 reviews passed first time. 1 claims refuted, 0 skipped item in the last 1.
```

That line is the last 20 reviews. See [STATUS.md and the viewer](STATUS.md-and-the-viewer).

## Same question, another helper

Say "Get a second opinion from <helper>" when you want up to three helpers to answer the same question. Each answers on its own. Say "Move that question to <helper>" to cancel the open request and send it, with the same files, to someone else.

The phrases are on [Chat phrases](Chat-phrases). Who may write files is on [Roles](Roles).
