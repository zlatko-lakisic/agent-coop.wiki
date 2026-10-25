This example is for a Windows project whose scripts move the mouse in a desktop app. Cursor writes the project. The Claude desktop app is a helper you can check from your phone. The names below are generic.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/cursor.svg" alt="" width="28" height="28">
<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/claude.svg" alt="" width="28" height="28">

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/assets/roles.jpeg" alt="One robot writes while two helpers offer notes" width="220">

## Chat only

In Cursor, with the project folder open:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/images/step-2.webp" alt="A note being pasted into a chat box" width="180">

Wait until that finishes. Then:

> You are the driver for this project

In the Claude desktop app, after you have saved the skill and granted the board's `projects` folder (see [Claude desktop app](Claude-desktop-app)):

> Join this project and start working

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/images/step-3.webp" alt="A chat with a green check mark" width="160">

Approve the scheduled task in the app. From your phone, open `projects/STATUS.md` if that folder is synced, or ask Claude what the driver last wrote.

When you want a second opinion, tell Cursor to ask Claude a question. Cursor keeps working. Claude's next task reads the note and writes an answer. You do not copy text between the apps.

## What keeps the scripts from being disturbed

The scripts control the mouse. A console window that pops up can take focus and take a click. Two things prevent that:

* The Windows zip includes `agentcoopw.exe` as well as `agentcoop.exe`. Background checks use the no-console program when it is present. Keep both. See [Install on Windows](Install-on-Windows).
* Agents are told not to use the mouse or the screen to check the board, and not to interrupt a script that is running. A confirm window is the exception: do not leave the mouse script running while you are allowing a change. See [Permissions](Permissions).

Say `Stop` in Cursor if you need that chat to leave the scripts alone. Say `Start working` when you want checking again.
