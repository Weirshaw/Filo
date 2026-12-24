[Filo home](../../README.en.md) · [Chinese](../zh-CN/start.md) · [Install and verify](download.md)

# Pair your PC and phone

Scan a code from your PC to pick up your conversations. Filo includes all available threads from both Codex and Antigravity by default, so you can skip the thread picker. Just have your phone? [Try the offline demo](demo.md).

## Get both devices ready

- **Windows 10 or 11, x64** — Sign in to Codex or Google Antigravity as usual. You only need one. Unzip Filo and keep the `runtime` folder next to the executable.
- **Android 11 or later** — Use an ARM64 device with a working system WebView. Open Filo and stay on **Connect your PC**. [Install and verify](download.md)
- **Network** — Connect both devices to the same trusted network and keep your PC awake. Local pairing works without Tailscale. On cellular data or another Wi-Fi network? [Set up remote access](remote.md).

The apps use Chinese. The illustrations show the same controls in English.

## 1. Connect a phone from Windows

Open **`Pocket.exe`** to start Filo. In **Overview**, choose **Same network**, then click **Connect phone** in the top right.

<a href="../../assets/connect-en.png"><img src="../../assets/connect-en.png" width="700" alt="The Windows overview with Same network selected and Connect phone in the top right."></a>

## 2. Review access and generate the QR code

Codex and Antigravity both start with **All shared**. Your phone can read existing conversations and new ones as they appear. Uncheck an agent to leave it out. Any limits you’ve already set on the PC still apply.

<a href="../../assets/defaults-en.png"><img src="../../assets/defaults-en.png" width="619" alt="A new pairing includes all available Codex and Antigravity threads with replies and approvals enabled."></a>

- **Allow replies** lets you follow up in the original thread. For Antigravity, keep the [Pocket connector](agents.md#allow-text-follow-ups-in-antigravity) online. You can read messages without it.
- **Allow approvals** lets you decide on individual requests. Filo never approves automatically. You can review eligible Codex requests that reach Filo. For now, review Antigravity requests in Antigravity itself.
- **More access** keeps actions like starting a thread, transferring files and viewing Git changes off until you enable them.

If this is the access you want, select **Review access → Create QR code**. You can [limit access](privacy.md) to one project or make the phone read-only now or after pairing.

The code works once and expires after three minutes. Keep the window open. Closing or minimizing it invalidates the code. Only scan a code from your own PC and keep it private.

## 3. Scan and compare fingerprints

Tap **Scan to connect**, allow camera access when prompted and scan the code on your PC. Already paired with another computer? Go to **… → Settings → My computers → Add computer**.

<a href="../../assets/scanner-en.png"><img src="../../assets/scanner-en.png" width="348" alt="Scan to connect on the Android connection screen."></a>

Compare **all eight fingerprint characters** on both devices, including case. Tap **Confirm** only on an exact match. Otherwise cancel and check your devices and network.

## 4. Open a familiar conversation

On your phone, choose **All**, **Codex** or **Antigravity**. Open a familiar thread and check that the project, title and latest reply match what you see on your PC.

<a href="../../assets/task-en.png"><img src="../../assets/task-en.png" width="390" alt="A sample conversation about a festival opener with three pending requests."></a>

Your most recent threads appear first. Scroll to the bottom and choose earlier Codex or Antigravity conversations to load more. Search covers the threads you’ve loaded. [Troubleshoot a connection](help.md)

## Send a reply or adjust access

Type your message and tap Send once. **Received in thread** means it arrived. If it stays queued or the delivery status is unclear, check the original conversation on your PC before sending again.

If you see **Read only**, open **Paired devices → Access** on your PC and check that replies are enabled for this phone. For Antigravity, also check the [Pocket connector](agents.md#allow-text-follow-ups-in-antigravity). Let the phone sync. You don’t need to pair again, and saved drafts stay put until you send them.

<a href="../../assets/allow-en.png"><img src="../../assets/allow-en.png" width="211" alt="Access and Remove next to a paired device on Windows."></a>

Keep your PC awake and online. You can minimize Filo to the system tray. The next time you open Filo on your phone it will try to reconnect.

[Set up remote access](remote.md) · [Manage access](privacy.md) · [Troubleshooting](help.md)
