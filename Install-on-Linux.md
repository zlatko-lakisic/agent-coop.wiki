This page is for installing Agent Co-op on Linux. It covers the binary, the zipapp, and the background schedule.

Say this in an agent that can run commands:

> Install Agent Co-op from github.com/zlatko-lakisic/agent-coop

That downloads a published release and checks the hash. It does not clone the repo. Added in 0.2.9. A board that already has `projects.json` or `agents.json` is installed, even with no `bin/VERSION`. Say Update Agent Co-op instead of installing again.

## Which file

From the [releases page](https://github.com/zlatko-lakisic/agent-coop/releases):

* x64: `agentcoop-linux-x64`
* arm64: `agentcoop-linux-arm64`
* Any Linux with Python: `agentcoop.pyz`

The board is `~/.agent_board`. The program is `~/.agent_board/bin/agentcoop`. Setup can add that folder to PATH.

## Background schedule

`agentcoop start` turns on a check every 5 minutes. Added in 0.2.0.

On Linux it uses a systemd user timer when `systemctl --user` works. The unit names are `agentcoop-tick.service` and `agentcoop-tick.timer` under `~/.config/systemd/user/`. If systemd is not available for your user, it uses cron. If neither is available, start exits and prints the `agentcoop tick` command so you can run that every 5 minutes some other way.

<details>
<summary>From a terminal</summary>

```text
chmod +x agentcoop-linux-x64
./agentcoop-linux-x64 setup --schedule yes --every 5
agentcoop start
agentcoop status
```

`agentcoop status` says whether the schedule is on.

</details>

See [Background runs](Background-runs).
