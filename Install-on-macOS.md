This page is for installing Agent Co-op on a Mac. It covers Gatekeeper, and which file to pick for Intel or Apple silicon.

Say this in an agent that can run commands:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

That downloads a published release and checks the hash. It does not clone the repo. Added in 0.2.9. A board that already has `projects.json` or `agents.json` is installed, even with no `bin/VERSION`. Say Update Agent Co-op instead of installing again.

## Which file

From the [releases page](https://github.com/zlatko-lakisic/agent-coop/releases):

* Apple silicon: `agentcoop-macos-arm64`
* Intel: `agentcoop-macos-x86_64`
* Either Mac, if Python is installed: `agentcoop.pyz` (the zipapp)

The board is `~/.agent_board`. The program is `~/.agent_board/bin/agentcoop`. Setup can add that folder to PATH. Open a new terminal afterward.

## Gatekeeper

Release binaries are not signed or notarized yet. That is still open. The first time you run the Mac binary, Gatekeeper may say the app cannot be opened.

Open System Settings, then Privacy and Security, and allow the app. If Python is installed, you can skip the binary and run `python3 agentcoop.pyz setup` instead.

<details>
<summary>From a terminal</summary>

```text
chmod +x agentcoop-macos-arm64
./agentcoop-macos-arm64 setup
```

On Intel, use `agentcoop-macos-x86_64` in that command.

</details>

See [Troubleshooting](Troubleshooting) if the allow button does not appear.
