[Filo home](../../README.en.md) · [Chinese](../zh-CN/help.md) · [First connection](start.md)

# Where did you get stuck?

Keep your pairing and drafts. **If you’re unsure whether a message, new thread or approval went through, check your PC before trying again.**

## Installation and pairing

**I only see Pocket.exe.** This is Filo’s Windows launcher. Extract the entire ZIP and keep the `runtime` folder beside it. The Windows build has no publisher signature. If Windows flags a risk, stop and verify the source. Leave security protections enabled.

**My code expired.** Keep the QR window open. A code is valid once for up to three minutes and expires when claimed, closed or minimized. Review access before issuing another one. Compare fingerprints every time. Cancel if they differ.

**Both devices use the same Wi-Fi but won’t connect.** Check that the PC is awake, Filo is running and the selected network adapter matches the current network. Guest networks and client isolation may block traffic. Review private-network firewall rules only on networks you trust and manage. Keep ports off the public internet.

**I lost access after leaving home.** Check that Windows is in Remote, Tailscale is online and the phone has selected its remote pairing. Network authorization alone does not guarantee the PC is reachable. [Remote checklist](remote.md).

## Conversations and controls

**I can’t find my thread.** Select the right PC in My computers, switch to All and clear search and filters. New pairings include all available conversations from both agents. For an older thread, scroll down and load earlier conversations before searching. Check Agents and Paired devices → Access on Windows. An empty thread may need its first message on the desktop.

**The list is visible but replies look stale.** Syncing or Not yet updated can mean you still see old content. Each agent refreshes separately. Wait for that source. The keep-connected notification does not confirm new replies.

**I can read but can’t send or start a thread.** Check … → Settings → This device’s access. Replies are enabled by default on a new pairing. For Antigravity, also [check the connector](agents.md#allow-text-follow-ups-in-antigravity). Starting a thread requires a separate permission. [Check the requirements](agents.md)

**A message is queued or its status is unclear.** Check the thread on your PC before you send it again. Submitted means the connector received the message. Work may still be running. Automatic wake-up for Codex is off by default and requires permission on the PC and for this device.

**Why don’t I see a request when approvals are on?** You decide on each request Filo can handle. Codex can send some command and file change requests. The Antigravity connector can’t send approval decisions back, so use Antigravity for those. If a model or balance is unknown, check your account on the PC.

**New Antigravity threads stopped appearing.** If Filo can’t confirm that a thread was created from your phone, older threads stay visible while new ones are held back. Check Antigravity before trying again. On Windows, go to Agents and confirm the outcome. Future conversations will appear automatically. To share a thread from the gap, select it on the PC.

**The keyboard is missing.** Keep your draft and tap the field again. If prompted, try Retry once. If necessary, choose Switch input method. Some keyboards report visibility incorrectly and retrying may not restore them. Keep app data intact.

## Two messages you might see

**Can't reach your PC.** Wake the PC, check Filo and try Retry now. Keep the pairing.

<a href="../../assets/failure-en.png"><img src="../../assets/failure-en.png" width="339" alt="A temporary connection failure. Keep the pairing and drafts while checking the PC."></a>

**Replies disabled.** Check Paired devices → Access on Windows. You can still write a draft. It stays on the phone until you send it yourself.

<a href="../../assets/read-info-en.png"><img src="../../assets/read-info-en.png" width="355" alt="Follow-ups disabled. The phone keeps drafts and won’t send them after a grant."></a>

## Give feedback

Try the offline demo first. Include both app versions, phone model, operating systems, agent, connection mode, minimal steps, expected result and what happened. For latency, time the appearance of the list and a fresh reply separately.

Leave out real messages, file paths, screenshots, QR codes, fingerprints, accounts, sign-in links and raw logs. For possible unauthorized access, leaks or a lost device, [revoke access](privacy.md) and follow the [security reporting instructions](../../SECURITY.en.md).
