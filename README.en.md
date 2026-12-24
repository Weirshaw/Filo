<p align="center">
  <a href="https://weirshaw.github.io/Filo/index.en.html">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/filo-en-dark.png">
      <img width="100%" src="assets/filo-en.png" alt="Filo · Step away. Keep the thread. A Codex conversation on Android.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://weirshaw.github.io/Filo/index.en.html">Website</a> &nbsp; · &nbsp; <a href="docs/en/start.md">Setup guide</a> &nbsp; · &nbsp; <a href="docs/en/demo.md">Offline demo</a> &nbsp; · &nbsp; <a href="README.md">Chinese</a>
</p>

**Start a conversation with Codex or Google Antigravity on Windows. Pick it up on Android with Filo.**

You ask Codex to run the tests before you leave your desk. On the way home, you check your phone and see two failures. Just reply, “Fix those two first.” The error messages are already in the thread.

## Quick start

Sign in to Codex or Google Antigravity on your Windows PC. [Install Filo](docs/en/download.md) on both devices and connect them to the same trusted network.

1. **Choose a thread on your PC.** Open `Pocket.exe` to start Filo. If you use Antigravity, first choose what to share under **Agents**. From **Overview**, select **Same network → Connect phone**. Pick your agent and choose one conversation under **Selected threads**.
2. **Choose what your phone can do.** Turn on **Allow replies** to keep chatting. For Antigravity, [enable the connector](docs/en/agents.md#allow-text-follow-ups-in-antigravity) too. For read-only access, clear replies and approvals and leave the other permissions off. Review your choices and generate the QR code.
3. **Scan the code.** In Filo on Android, tap **Scan to connect**. Confirm only if all eight fingerprint characters match. Open the thread on your phone. If the latest reply matches the one on your PC, you’re connected.

[Illustrated setup guide](docs/en/start.md) · [Just have your phone? Try the offline demo](docs/en/demo.md)

## What you can do on your phone

Looking for a file in a long thread? Tap the folder in the top right and choose **Outputs** to jump to the reply that includes it. To revisit a question, choose **Quick recap**. Tool activity stays collapsed until you want the details.

| Action | Codex | Google Antigravity |
| --- | --- | --- |
| Continue a thread | Turn on **Allow replies** for this phone | Enable the Pocket connector and allow text replies for both the shared threads and this phone |
| Review requests | With approvals enabled, review eligible commands and file changes that Filo receives | Review on your PC |
| Check results | Download access lets you preview supported images or save files. Git changes require project access and a separate permission | Read replies on your phone and open files on your PC |
| Start a thread | With permission, start a thread in a project you’ve shared | With permission, use the connector’s dedicated project only |

[Compare features and permissions](docs/en/agents.md) · [How Filo handles your data](docs/en/privacy.md)

## Before you head out

On the same network, your phone connects directly to your PC. To use cellular data or another Wi-Fi network, pair separately over Tailscale. Leave your PC awake and online with Filo running in the system tray. Filo will try to reconnect the next time you open it on your phone.

[Set up remote access](docs/en/remote.md) · [Troubleshoot a connection](docs/en/help.md)
