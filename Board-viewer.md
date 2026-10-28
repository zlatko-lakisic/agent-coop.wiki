# Board viewer

Added in 0.2.11.

Say **Open the Agent Co-op viewer** to open the local timeline on this computer. Agents do not connect to it.

The page shows messages, progress, reviews, shared files, stalls, and settings. The overview rail on the right stays in view while you scroll. Live updates arrive without a refresh.

## Phone

Say **Open the Agent Co-op viewer on my phone**. You must confirm it. The computer prints a private URL, a one-use 6-digit code, and a QR code. On the phone, open the URL and enter the code. The phone view is read-only. Manage stays on the computer.

Use phone mode only on a trusted home network or over Tailscale. Plain HTTP on the local network can be read by others on the same network. Away from home, use a VPN such as Tailscale.

<details>
<summary>Commands</summary>

```text
agentcoop ui
agentcoop ui --phone
```

</details>
