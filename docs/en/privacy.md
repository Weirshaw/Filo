[Filo home](../../README.en.md) · [Chinese](../zh-CN/privacy.md) · [Report a security concern](../../SECURITY.en.md)

# What does sharing a conversation expose?

The agent continues working in its original project on the PC. Filo transfers authorized content to the phone so you can read it there. Read-only access can still reveal paths, commands, code or sensitive text already in the thread.

*This guide shows English labels for the Chinese-language preview.*

## Start with a narrow scope

1. Check global sharing in Agents on Windows. Codex sharing starts enabled. Antigravity requires an explicit selection.
2. Select sources for this device. Start with Selected threads. All shared can include future content. Older devices without individual settings may inherit the global scope. Review each device before expanding access.
3. For reading only, clear Allow replies and Allow approvals. Leave other actions off. With replies enabled, an agent can use tools, edit files or spend credits under its existing permissions. Disabling uploads and downloads does not prevent an authorized agent from changing a project. Use a separate work environment for strict isolation.

<a href="../../assets/read-en.png"><img src="../../assets/read-en.png" width="397" alt="Both follow-ups and approvals are clear for read-only access."></a>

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
