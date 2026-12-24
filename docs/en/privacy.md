[Filo home](../../README.en.md) · [Chinese](../zh-CN/privacy.md) · [Report a security concern](../../SECURITY.en.md)

# What can my phone see and do?

New pairings include **all shared conversations** from Codex and Antigravity, including earlier messages and new threads as they appear. **Allow replies** and **Allow approvals** are on by default. You decide on each request. Filo never approves a request for you.

## Change access for one device

Before pairing, adjust access in **Connect phone** on Windows. After pairing, open **Paired devices**, find the phone and click **Access**. If the same phone has a local and a remote pairing, change each one separately.

- **Share less.** For either agent, switch from **All shared** to **Projects** or **Selected threads**. A Codex project includes future threads in the same folder. An Antigravity project includes only the threads selected at that time.
- **Make the phone read-only.** Clear both **Allow replies** and **Allow approvals**. Leave **More access** off. Replies and approvals are independent, so turning off one leaves the other unchanged.
- **Save your changes.** Click **Review access → Confirm changes** and let your phone sync. You can keep the existing pairing. Filters on your phone only change what appears in the list.

<a href="../../assets/read-en.png"><img src="../../assets/read-en.png" width="397" alt="An example after limiting access to one thread and clearing replies and approvals."></a>

*This example shows a phone you’ve switched to read-only access.*

To restrict all your devices at once, change sharing under **Agents** on Windows. Each device stays within the limits you set there.

Antigravity text replies require the [Pocket connector](agents.md#allow-text-follow-ups-in-antigravity) to be online. It can’t send approval decisions back to Antigravity. Filo can handle some Codex command and file change requests. Review other prompts in the original app.

Even a read-only phone can see paths, commands, code and sensitive text in the conversation. A reply can prompt the agent to use credits, run tools or modify files. Turning off uploads and downloads only limits file transfers. The agent keeps its existing permissions. Use a separate workspace if you need strict isolation.

## Where data goes

| Location | What it handles |
| --- | --- |
| Windows PC | Windows DPAPI protects identity and pairing records under the current user. Desktop applications manage projects, accounts and agent history. Uploaded attachments may remain as regular files in `uploads`, even after an incomplete send |
| Android | A key managed by Android Keystore protects saved pairings, text drafts, pending receipts and optional private network state. Draft recovery lasts about 12 hours. Reading markers cover up to 120 conversations. Markers older than seven days are excluded from recaps |
| Between devices | Authorized content travels over HTTPS. Local connections can go directly to the PC. Remote use requires separate Tailscale authorization and may use an encrypted relay. The network service can process accounts, device names, public keys, network addresses and connection records |
| Agents and providers | Codex or Antigravity may send messages, project context, tool results and attachments to the configured providers under their terms and organization policies. Antigravity follow-ups may appear in local command-line arguments or component logs |
| Other apps | Keyboards, clipboards, browsers, galleries, saved files and backups have their own retention policies. Filo cannot delete their copies |

Offline demo actions and drafts stay off the PC and model services. Local recaps use excerpts from synced text without making a separate model call.

Save for PC associates a marker with a thread on your PC. During the connection, Windows holds information in memory including the device, agent, thread title, short project name and conversation ID. A title may contain part of a message. The PC can see markers from all paired devices. A phone only sees its own. [Marker limits and removal](agents.md)

## Android permissions and screen capture

- The **camera** scans pairing codes. You can also choose **Scan an image** to select a saved code on your phone. Treat a code as a temporary credential.
- **Networking and network state** allow connections and connectivity checks. Change network state meets Android’s connected-device foreground service requirements. The built-in client does not route other apps’ traffic.
- **Notifications and foreground service** support the optional Keep connected notification. Normal connections work without notification access. Keeping a connection uses power and data. See [remote access](remote.md).
- **Screen capture** is allowed in lists and conversations by default. Recording and casting may also work. Turn on … → Settings → Capture protection for added privacy. Filo enables protection while scanning, checking fingerprints and in the background. It cannot recall past captures or prevent an external camera from filming.

## Pause, revoke or respond to a lost phone

<a href="../../assets/allow-en.png"><img src="../../assets/allow-en.png" width="211" alt="Access and Remove appear beside each device. Check which one you selected."></a>

**If a phone is lost**, open Paired devices on every paired PC and remove the phone’s local and remote pairings. If you are unsure which device to remove, click **Stop** first. Revoke any unused node separately in Tailscale, then check recent agent activity and file changes.

- To pause a single device, clear every agent for it and confirm. Restore the desired scope later. Review Windows automatic connection after editing permissions.
- Removing an inactive connection on the phone does not notify that PC. Revoke there as well. Removing the current pairing can clear its drafts, reading markers and credentials. Save important text first.
- Revocation blocks future access. An offline phone learns about the change at its next check. Previously seen content, saved files and tasks already accepted by an agent can persist. Inspect the original conversation before stopping work.

[Report privately](../../SECURITY.en.md) · [Tailscale privacy](https://tailscale.com/privacy-policy) · [OpenAI privacy](https://openai.com/policies/privacy-policy/) · [Google privacy](https://policies.google.com/privacy)
