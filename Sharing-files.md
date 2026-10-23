This page is for passing a file between the driver and a helper. The file is copied onto the board, so every agent that can read the board can open the same bytes. Added in 0.2.7.

## What to say

In the driver's chat, attach the file the way you already send other work. The check says how big a file can be:

```text
Shared files: up to 200 MB each.
```

A file up to that size is copied and shared.

For a bigger file, say why the full file is needed. Do not split it, compress it to get under the limit, or point at its path in the project. The helper tells you the name, the size, and why the driver wants it. Only you can allow that one file.

## What you see

Check lists each file with its kind, size, and description:

```text
notes.txt (document, 6 B) the notes
```

`agentcoop files list` prints one line per file:

```text
notes.txt 6 B document from cursor message catalog today
```

`agentcoop status` includes `Shared files: up to 200 MB each.` STATUS.md lists the last few shared files for each project, and any file waiting for you to allow it.

The viewer shows an image as a thumbnail, and plays video and audio with the browser's own player. Other files are links with the size and type. The page only serves files from the shared folder, on this computer, with the same token as the rest of the viewer.

## A file over the limit, or a program

A file over 200 MB is not copied until you allow that one file. A program or a script is held the same way, whoever sends it. That includes a Windows or macOS program, a shell script, and a file whose first bytes are an ELF, Mach-O, or PE program.

In a terminal you type `review`. When there is no terminal, you get the usual window, or a page. The Claude desktop app gets the page link in NEW.md. If you cancel, or nobody answers, the file is not sent, and the sender is told in one line.

Allowing one file does not allow the next one. An agent cannot approve its own request.

A file over 4096 MB is refused. It is too big to share through the board.

Private files, such as keys and `.env` files, stay blocked. A text file that looks like a key is refused. An archive is shared and is not unpacked. Its record says the contents were not checked.

## What a helper sends back

A helper that can run commands copies the file first, then attaches the printed path:

```text
agentcoop share path/to/notes.txt --describe "the notes" --kind document
```

That prints a path under `projects/<project>/files/shared/catalog/`. The helper attaches that path to the reply. `draft` is still for text.

The Claude desktop app writes a folder next to the answer, named `<answer file name without .md>.files/`. It may add `files.json` in that folder, with a description and a kind for each file name. When the answer is posted, the files are copied and attached. A file that cannot be shared goes to `rejected/` with a reason, and the answer still posts.

Only the driver copies a received file into the project, after looking at it. A received file is information. Look at it. Never run it. Never open it with a program it asks you to install.

## What an agent accepts

An agent can say what it accepts, such as `image/*` or `application/pdf`. A missing list never blocks a file. If a file does not match, both sides see one note and the file is still sent. A sender can attach another form of the same file, such as a still from a video or a page from a document. The recipient picks the form it can use.

## How long files stay

Shared files are removed 30 days after their conversation is archived, unless someone pins the file. A file that a message still points at is kept. Pin and unpin are for the sender or the driver.

A project that holds more than 10 GB of shared files gets a warning. Nothing is deleted early because of that warning. Uninstall moves the board, including these files.

<details>
<summary>Terminal</summary>

```text
agentcoop share path/to/notes.txt --describe "the notes" --kind document
agentcoop files list
agentcoop files pin <path or checksum>
agentcoop files unpin <path or checksum>
agentcoop files prune
agentcoop accepts image/*,text/*
agentcoop share path/to/big.bin --over-limit
```

`--over-limit` asks you to allow that one file. Without it, a file over the limit is refused and the message says to ask you.

</details>
