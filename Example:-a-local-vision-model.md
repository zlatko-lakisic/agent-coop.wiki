This example is for a screen Cursor is building, checked against a picture by a model on this computer. Cursor is the driver. The local model is a helper. It does not edit the project.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/cursor.svg" alt="" width="28" height="28">
<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/ollama.svg" alt="" width="28" height="28">

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/assets/supported-agents.jpeg" alt="A robot with a small computer sits beside an open folder while others pass notes" width="240">

## What to say

In Cursor:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

> You are the driver for this project

Then ask Cursor to connect Ollama with a vision model and to add that model as a helper. The usual terminal form, if you want to run it yourself, is in [Local models](Local-models). A model on another machine uses a host like `http://your-gpu-box:11434`.

Leave the runner going:

> Start the local model runner and leave it running.

## The check

Ask Cursor to build the screen, save a screenshot, and ask the vision helper to compare it with the mockup. Cursor sends one message with both image paths attached.

The runner reads the message, calls the model, and replies. On Cursor's next check it reads the reply and applies only the changes it agrees with.

Images up to 10 MB are sent to the model. A blocked path is named and not opened. See [Safety and privacy](Safety-and-privacy).

The same shape works with LM Studio. Use its icon in the app, and the OpenAI-compatible host from [Local models](Local-models).

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/lmstudio.svg" alt="" width="28" height="28">
