[Filo home](../../README.en.md) · [Chinese](../zh-CN/remote.md) · [Install and verify](download.md)

# Use Filo away from home

On the same trusted network, [pair directly](start.md). For mobile data, another Wi-Fi network or a hotspot, use Remote. Try it while you have both devices in front of you.

**Local and remote access use separate pairings and two slots.** Switching modes on the PC can interrupt an active connection. Save important drafts and check pending sends, approvals and new conversations first.

*This guide shows English labels for the Chinese-language preview.*

## 1. PC · Join Tailscale

[Install Tailscale for Windows](https://tailscale.com/download/windows). Sign in to a network you’re allowed to use. Choose **Remote** in Filo. If Filo still asks for sign-in, check Tailscale on the PC and press F5 in Filo.

<a href="../../assets/remote-en.png"><img src="../../assets/remote-en.png" width="680" alt="Remote selected. Windows is prompting for Tailscale sign-in."></a>

*If the sign-in prompt appears, open Tailscale on the PC first. Filo on Android has a built-in Tailscale client.*

## 2. PC · Create a remote pairing

With **Remote** selected, click **Connect phone**. Pick just the agent and conversation you need. For read-only use, clear approvals and follow-ups and leave other actions off. [Review access with pictures](start.md)

<a href="../../assets/remote-ready-en.png"><img src="../../assets/remote-ready-en.png" width="680" alt="Connect phone appears at the top right once the remote network is ready."></a>

Already paired for remote use with the same address? Select Resume connection. Keep your local pairing.

## 3. Phone · Join the same private network

1. Tap Scan to connect. For an existing local pairing, go to … → Settings → My computers → Add computer. Scan and compare all eight fingerprint characters. Cancel if they differ, including case.
2. If prompted, tap Authorize network and connect. Authorize the phone on Tailscale’s official page and pick the network that includes the PC. The app may skip this step if already authorized.
3. Return to Filo. Compare the fingerprints again and confirm. If the three-minute code has expired, generate another on the PC and recheck it. Keep the existing private network authorization.

## 4. Try another network

Keep the PC awake on its usual network. On the phone, switch to cellular data or a second phone’s mobile hotspot. Reopen Filo. After Syncing clears, look for a **recently updated reply** from the PC.

**A fresh reply confirms the connection.** If only the old list appears, check that the PC is running Filo in remote mode and that the devices share a private network. The PC needs a private IPv4 address and device DNS name. The network policy must allow the phone to reach TCP 4386 on this PC. Keep that port off the public internet. [Connection help](help.md)

## Will I need to scan next time?


Filo tries to restore a valid pairing. Successful sync extends each pairing independently. Windows writes the renewal at most about once every 12 hours. Pair again after about 30 days without a successful sync, if you remove the device or if its identity changes. **Tailscale sign-in and Filo pairing are separate.** Keep your pairing if the network asks you to sign in again.

- **Keep connected** is off by default. After remote pairing, find it under … → Settings → Connection and allow notifications. Keeping the network active uses power and data. The persistent notification indicates that the service is running. It does not announce new tasks. The service does not poll threads or renew pairings in the background. You may need to enable it again after rebooting, updating, switching PCs or Android stopping the process.
- **Connect at Windows sign-in** is off by default. Review the remote scope before enabling it in the overview. The portable app also requires a startup shortcut to `Pocket.exe` as described in Startup settings. Review again after permissions change. Keep the PC awake, online and running Filo.
- **Multiple computers.** The phone saves up to eight connections and uses one at a time. A PC accepts up to eight pairings. The built-in client uses one Tailscale identity at a time. A different network account may require reauthorization.

**Why is Antigravity read-only after a restart?** Exiting Filo on Windows ends the current Antigravity sharing and follow-up session. If you explicitly saved automatic connection settings, Filo can restore read-only sharing for the selected threads. Otherwise, select them again. To send a message, re-enable follow-ups using the [component and device permissions guide](agents.md). Minimize to the tray to keep the current session.

Traffic may use an encrypted relay. Tailscale plans, terms and organization policies apply separately. Personal is restricted to eligible non-commercial use. [Terms](https://tailscale.com/terms) · [Plans](https://tailscale.com/pricing) · [Privacy](https://tailscale.com/privacy-policy)

[Connection problems](help.md) · [Remove a device](privacy.md)
