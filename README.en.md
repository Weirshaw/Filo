**[Filo website](https://weirshaw.github.io/Filo/index.en.html)** · [Chinese](README.md) · **English**

![Filo. Step away. Keep the thread. An Android demo of a film edit waiting for review.](assets/filo-en.png)

**Filo brings your Codex and Google Antigravity conversations from Windows to Android.** Check the latest reply, add a note or save a thread for when you’re back at your desk.

[Try the offline demo](docs/en/demo.md) · [Connect your PC](docs/en/start.md) · [Set up remote access](docs/en/remote.md)

> **2.0.0-rc.25 is a private preview. Downloads are not public yet.** This repository contains documentation. GitHub’s automatic source archives do not include the apps. [Installation and updates](docs/en/download.md)

## Start with one conversation

You’ll need an ARM64 phone running Android 11 or later and a Windows 10 or 11 x64 PC signed in to either agent. Join the same trusted network. The preview runs in Chinese. The guide and illustrations use English labels.

1. **PC** — Extract the Windows ZIP and open `Pocket.exe`. Check that Filo found Codex. For Antigravity, open **Agents**, pick a thread and click **Share read-only**.
2. **PC** — Select Same network → Connect phone. Pick the agent, then Selected threads. Choose one thread. For read-only access, clear follow-ups and approvals and leave all other actions off. Review and generate the code.
3. **Phone** — Tap Scan to connect. Confirm only if all eight fingerprint characters match, including case. Look for the same project, title and latest reply.

<a href="assets/pair-result-en.png"><img src="assets/pair-result-en.png" width="405" alt="One film thread in the Codex tab. The lower right says Read only."></a>

*Sample data. You can draft a reply while access is read-only. Send it yourself after enabling replies on Windows.*

## What works on your phone?

| Task | Codex | Google Antigravity |
| --- | --- | --- |
| Read an existing thread | Within the scope you grant | Select threads on the PC first |
| Reply | Enable follow-ups | Enable the Pocket connector and allow replies for both the shared threads and this phone |
| Review a request | Eligible commands and file changes handled by Filo | Review on your PC |
| Check results | Read replies, preview supported images or save files with permission | Read replies here and open files on the PC |

On the train, you remember a small change. “Keep the waves. Delay the title by a second.” Send that in the original thread. To review the film on a larger screen, choose … → Save for PC → Review result. Find it in From your phone on Windows.

Your desktop agent manages the project and sign-in. Shared content travels to the phone. Live actions may edit files and use your provider’s quota. Remote access needs Tailscale and an awake PC running Filo.

[New threads, models and permissions](docs/en/agents.md) · [Data and revocation](docs/en/privacy.md) · [Troubleshooting](docs/en/help.md) · [Security](SECURITY.en.md)
