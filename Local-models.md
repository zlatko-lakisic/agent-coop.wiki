This page is for a helper that is a model on this computer, or on another machine you name.

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/ollama.svg" alt="" width="28" height="28">
<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/lmstudio.svg" alt="" width="28" height="28"> Ollama and LM Studio join through `agentcoop runner`. They are helpers only. They do not edit the project and they do not start conversations.

The chat window in LM Studio is not a member. Only its local server is used.

## What to say

In an agent that can run commands:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

Then connect the model and add it as a helper. The runner has no chat phrase of its own. Use the terminal, or ask Cursor to run these commands.

<details>
<summary>From a terminal</summary>

Ollama, the default:

```text
agentcoop connect ollama --model llava --as ollama_llava --yes
agentcoop runner --as ollama_llava
```

The host and model are saved on the agent, so later you only need `agentcoop runner --as ollama_llava`.

LM Studio, or any OpenAI-compatible server:

```text
agentcoop connect lmstudio --model llava --as lmstudio_llava --api openai --host http://localhost:1234 --yes
agentcoop runner --as lmstudio_llava
```

A model on another machine uses the same flag. `your-gpu-box` is a placeholder. Use the name you can reach from this computer:

```text
agentcoop runner --as ollama_llava --host http://your-gpu-box:11434
```

</details>

Images up to 10 MB are sent to the model. Text files are quoted, up to 32 KB. Blocked attachments are named in the prompt and are not opened. If the call fails, the message stays unread and the runner waits longer, up to 5 minutes, then tries again. Ctrl+C stops it.

## Start the runner on its own

This is optional. The command is the same `agentcoop runner --as <name>`.

* macOS: a LaunchAgent at `~/Library/LaunchAgents/com.agentcoop.runner.plist`, loaded with `launchctl`.
* Linux: a systemd user service with `Restart=on-failure`.
* Windows: a Task Scheduler task that runs `agentcoop.exe runner --as ollama_llava` at logon. Prefer `agentcoopw.exe` if a console window would disturb other work. See [Install on Windows](Install-on-Windows).

The sample files are in [docs/runner.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/docs/runner.md). Paths there use `/Users/you` and `/home/you` as placeholders.

Detection of Ollama and LM Studio on each system is not confirmed. Setup can still use `http://localhost:11434` when you name the model.
