[Filo home](../../README.en.md) · [Chinese](../zh-CN/help.md) · [First connection](start.md)

# Where did you get stuck?

Keep your pairing and drafts. **If a send, creation or approval has an uncertain result, check the original thread on the PC before trying again.**

*This guide shows English labels for the Chinese-language preview.*

## Installation and pairing

**I downloaded Source code but can’t find the app.** GitHub archives the documentation repository. See [files and verification](download.md). If no public APK and Windows ZIP are available, wait for the release. Avoid unofficial mirrors.

**I only see Pocket.exe.** This is Filo’s Windows launcher. Extract the entire ZIP and keep the `runtime` folder beside it. The Windows build has no publisher signature. If Windows flags a risk, stop and verify the source. Leave security protections enabled.

**My code expired.** Keep the QR window open. A code is valid once for up to three minutes and expires when claimed, closed or minimized. Review access before issuing another one. Compare fingerprints every time. Cancel if they differ.

**Both devices use the same Wi-Fi but won’t connect.** Check that the PC is awake, Filo is running and the selected network adapter matches the current network. Guest networks and client isolation may block traffic. Review private-network firewall rules only on networks you trust and manage. Keep ports off the public internet.

**I lost access after leaving home.** Check that Windows is in Remote, Tailscale is online and the phone has selected its remote pairing. Network authorization alone does not guarantee the PC is reachable. [Remote checklist](remote.md).

## Conversations and controls

**I can’t find my thread.** Check My computers, return to All, then clear search and filters. Check Agents on the PC and Paired devices → Access. Select Antigravity conversations manually. An empty thread may need its first message on the desktop.

**The list is visible but replies look stale.** Syncing or Not yet updated can mean you still see old content. Each agent refreshes separately. Wait for that source. The keep-connected notification does not confirm new replies.

**I can read but can’t send or start a thread.** Open … → Settings → This device’s access. Follow-ups, approvals, creation and files have different controls. For individual threads only, create on the PC and share that thread. [Check agent requirements](agents.md).

**A message is queued, submitted or awaiting a receipt.** Open the original thread on the PC for desktop queues. A component receipt does not mean the task finished. Check earlier messages, tasks and results first. Codex automatic wake-up is off by default and needs both global and device access.

**An approval, usage figure or model name is missing.** Only eligible Codex requests handled by Filo and authorized for this device appear. Review Antigravity prompts on the PC. Filo may omit uncertain account or model details. Unknown usage does not mean zero remaining.

**The keyboard is missing.** Keep your draft and tap the field again. If prompted, try Retry once. If necessary, choose Switch input method. Some keyboards report visibility incorrectly and retrying may not restore them. Keep app data intact.

## Two messages you might see

**Can't reach your PC.** Wake the PC, check Filo and try Retry now. Keep the pairing.

<a href="../../assets/failure-en.png"><img src="../../assets/failure-en.png" width="339" alt="A temporary connection failure. Keep the pairing and drafts while checking the PC."></a>

**Replies disabled.** Check Paired devices → Access on Windows. You can still write a draft. It stays on the phone until you send it yourself.

<a href="../../assets/read-info-en.png"><img src="../../assets/read-info-en.png" width="355" alt="Follow-ups disabled. The phone keeps drafts and won’t send them after a grant."></a>

## Give feedback

Try the offline demo first. Include both app versions, phone model, operating systems, agent, connection mode, minimal steps, expected result and what happened. For latency, time the appearance of the list and a fresh reply separately.

Leave out real messages, file paths, screenshots, QR codes, fingerprints, accounts, sign-in links and raw logs. For possible unauthorized access, leaks or a lost device, [revoke access](privacy.md) and follow the [security reporting instructions](../../SECURITY.en.md).
