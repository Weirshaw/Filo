[Filo home](../../README.en.md) · [Chinese](../zh-CN/start.md) · [Install and verify](download.md)

# Pair your PC and phone

Start with read-only access. When the latest reply matches on both screens, you’re connected. If you only have the phone, [try the offline demo](demo.md) first. The preview runs in Chinese. The illustrations here use English labels.

## Get both devices ready

- **Windows 10 or 11, x64** — Extract the entire preview ZIP, including the `runtime` folder. Open **`Pocket.exe`** as your usual Windows user. The window says Filo.
- **Android 11 or later** — Use an ARM64 device with a working system WebView. Install the APK. Open Filo and stay on the **Connect your PC** screen. [Choose and verify your files](download.md)
- **Network** — Join the same trusted local network. Keep the PC awake. Local use works without Tailscale. On separate networks? [Set up remote access](remote.md).

## 1. PC · Pick a thread

Open a conversation in which you’ve already sent a message. Avoid sensitive projects. Note the project, title and latest reply. **You only need one of the following agents.**

**Codex** — If Codex appears in Overview, skip to step 2. Otherwise sign in to Codex on your PC, then in Filo select Agents → Check again → Back to Overview.

**Google Antigravity** — In Filo, open Agents → Choose threads or Manage threads. Select one thread. Turn off **Allow replies** and click **Share read-only · 1** at the bottom right. Reading works without installing the component.

<a href="../../assets/shared-en.png"><img src="../../assets/shared-en.png" width="641" alt="Antigravity on Windows with one thread selected and follow-ups off."></a>

*Check the count at the top right before sharing.*

## 2. PC · Set access for this phone

Return to Overview. Choose **Same network**, then **Connect phone** at the top right.

<a href="../../assets/connect-en.png"><img src="../../assets/connect-en.png" width="700" alt="Same network at the lower left, Connect phone at the upper right."></a>

Select the agent, then **Selected threads**. Search for the title, check its folder, select the thread and click **Done**.

<a href="../../assets/target-en.png"><img src="../../assets/target-en.png" width="580" alt="The first thread is checked. Its project folder is shown just below the title."></a>

For read-only access, clear **Allow replies** and **Allow approvals** if selected. Leave **More access** off.

<a href="../../assets/read-en.png"><img src="../../assets/read-en.png" width="406" alt="One thread. Both checkboxes are clear and other permissions are off."></a>

Click **Review access**. Check the title and look for **1 thread** and **Read only**. If everything matches, select **Create QR code**. Otherwise, choose **Change**.

<a href="../../assets/verify-en.png"><img src="../../assets/verify-en.png" width="588" alt="One read-only Codex thread. Confirm and generate the QR code at the bottom right."></a>

The single-use code lasts up to three minutes. Closing or minimizing the window invalidates it. Keep it private. The pictures use sample data. Scan only the code on your own PC.

## 3. Phone · Scan and compare

Tap **Scan to connect**, grant camera access when prompted and scan the code on your PC. If you already have a connection, go to … → Settings → My computers → Add computer.

<a href="../../assets/scanner-en.png"><img src="../../assets/scanner-en.png" width="348" alt="Scan to connect on the phone."></a>

Compare **all eight fingerprint characters** on both devices, including case. Tap **Confirm** only on an exact match. Otherwise cancel and check the devices and network.

## 4. Find the same reply

Select the agent on your phone. Find the same project and title, then compare the latest reply. In the example below, **Read only** appears at the lower right.

<a href="../../assets/pair-result-en.png"><img src="../../assets/pair-result-en.png" width="387" alt="The selected film project in Codex is marked read-only."></a>

**You can stop here if you just want to read.** Empty list? Clear search, switch to All, and check both the PC’s sharing scope and this phone’s access. [Troubleshoot the connection](help.md)

## Ready to reply?

1. **Antigravity only** — First [enable the Pocket connector and allow replies for the shared threads](agents.md). For Codex, skip to step 2.
2. On Windows, open **Paired devices → Access** for this phone. Turn on **Allow replies**. Keep approvals and file access off. Select **Review access → Confirm changes**. Your existing pairing stays in place.
3. Wait for sync. Verify the thread and **send once**. “Received in thread” means the message reached the thread. Look for a new reply to see what happened. If a receipt is unclear or the task is queued, check the PC first.

<a href="../../assets/send-en.png"><img src="../../assets/send-en.png" width="400" alt="Follow-ups are on. Approvals and other permissions remain off."></a>

*Only follow-ups are enabled for this Codex thread. Live messages can change files or use credits. Send any read-only drafts manually.*

Filo will try to restore a valid pairing next time. Minimize the Windows app to the tray and keep the PC awake and online. To pause access, click Stop on the PC.

[Set up remote access](remote.md) · [Manage access](privacy.md) · [Get help](help.md)
