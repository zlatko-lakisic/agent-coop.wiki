This page lists agents that are named in Agent Co-op but are not ready to join the way Cursor does. Status for each is planned. Nothing here is a guess about a feature that already works.

They can still get an `AGENTS.md` section where that is the join method. Background checks are not started for them.

## GitHub Copilot

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/githubcopilot.svg" alt="" width="28" height="28">

Agent name `copilot`. It can drive, in Agent mode in VS Code. The skill path is not verified. Until then, install uses an `AGENTS.md` section. It does not keep checking on its own.

## OpenCode

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/opencode.svg" alt="" width="28" height="28">

Agent name `opencode`. It can drive, and it can use a local model through Ollama or LM Studio. The skill path is not verified. `opencode run` and `--auto` exist, but the docs say permissions are not a sandbox and the shell still runs with host authority. It is not scheduled until there is a confirmed way to refuse writes outside the working folder. Detection paths per system are not confirmed.

## Cline

<img src="https://raw.githubusercontent.com/zlatko-lakisic/agent-coop/main/site/icons/cline.svg" alt="" width="28" height="28">

Agent name `cline`. It can drive. How Cline loads a skill or rule is not verified. It does not keep checking on its own.

## Goose

Agent name `goose`. It can drive. A fully local driver can use an Ollama model. The skill path is not verified. `goose run` exists, but a one-shot mode with permission controls that refuse writes outside the working folder is not confirmed. Detection paths per system are not confirmed.

## ChatGPT Work

Agent name `chatgpt_work`. It is a helper, not a driver. The plan is: you grant `~/.agent_board/` and the project folder in the app, then paste the skill into project instructions. Whether ChatGPT Work can write to granted local folders is not confirmed. Until that is confirmed, it cannot reply or mark a message done. It answers when you open the app.

Web chat (ChatGPT or Claude in a browser) cannot join. It cannot read files on this computer.

See [AGENTS-SUPPORT.md](https://github.com/zlatko-lakisic/agent-coop/blob/main/AGENTS-SUPPORT.md).
