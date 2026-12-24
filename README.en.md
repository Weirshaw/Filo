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

Sign in to Codex or Google Antigravity on Windows. [Install Filo](docs/en/download.md) on your PC and Android phone and connect them to the same trusted network.

1. **Open Filo on Windows.** Run `Pocket.exe` and choose **Same network → Connect phone**.
2. **Review access and generate a code.** Both agents start with **All shared**, so you can read existing and future conversations. **Allow replies** and **Allow approvals** are checked.
3. **Scan and pick up a conversation.** Tap **Scan to connect** on your phone. Confirm only if all eight fingerprint characters match. Before replying in Antigravity, [enable the Pocket connector](docs/en/agents.md#allow-text-follow-ups-in-antigravity) on your PC.

You decide on each request. Want to share just a few threads? Open **Paired devices → Access** on Windows. No need to pair again.

[Illustrated setup guide](docs/en/start.md) · [Just have your phone? Try the offline demo](docs/en/demo.md)

## What you can do on your phone

Looking for a file in a long thread? Tap the folder in the top right and choose **Outputs** to jump to the reply that includes it. To revisit a question, choose **Quick recap**. Tool activity stays collapsed until you want the details.

| Action | Codex | Google Antigravity |
| --- | --- | --- |
| Continue a thread | On by default | Text replies are on by default and need the Pocket connector running |
| Review requests | Decide on each eligible command or file change that Filo receives | Review in Antigravity. Its connector can’t pass a decision back from Filo |
| Check results | Grant download access to preview supported images or save files. Git diffs require project access and Git permission | Read replies on your phone and open files on your PC |
| Start a thread | With permission, start a thread in a project you’ve shared | With permission, use the connector’s dedicated project only |

[Compare features and permissions](docs/en/agents.md) · [How Filo handles your data](docs/en/privacy.md)

## Before you head out

On the same network, your phone connects directly to your PC. To use cellular data or another Wi-Fi network, pair separately over Tailscale. Leave your PC awake and online with Filo running in the system tray. Filo will try to reconnect the next time you open it on your phone.

[Set up remote access](docs/en/remote.md) · [Troubleshoot a connection](docs/en/help.md)
