[Filo home](../../README.en.md) · [Chinese](../zh-CN/agents.md) · [First connection](start.md)

# Conversations, results and controls

Windows sets the sharing scope first, then assigns access to each phone or tablet. The phone shows actions that the selected agent supports within that scope. Filters, search and pins only change what you see.

*This guide shows English labels for the Chinese-language preview.*

## Find what needs you

- Open **All** to see both agents or tap a single agent. Under …, Recent threads puts approvals first. Group by project keeps project order and shows counts even when collapsed. A colored dot identifies the project. For duplicate names, check the PC, agent and folder.
- Orange counts represent **requests**. … → Needs attention counts **conversations**. Three requests in one conversation mean a badge of 3 and just one row in that list.

<a href="../../assets/more-en.png"><img src="../../assets/more-en.png" width="364" alt="The conversation menu includes Recent, Group by project and Needs attention."></a>

## Find a result in a long thread

When you reopen a long thread, **While you were away** can show excerpts if there are several new messages, a result or a request. Tap one to jump to the reply. A couple of ordinary messages may appear without a recap.

- Tap the folder in a thread, then Quick recap for the exchange or Outputs for the original reply. With download access in a supported Codex thread, you can preview eligible images or save files. Check the relative folder for duplicate names. This view only lists files returned in the thread.
- Expand tool activity for details. Search, recaps and filters use synced content. Check the desktop for full history, media and older tool output.

<a href="../../assets/quick-en.png"><img src="../../assets/quick-en.png" width="364" alt="Review by question, skim replies or open results with the three tabs."></a>

## Pick up a thread on the PC

To watch a video on a larger screen or check whether a message went through, leave a marker for your return.

**On the phone** — In a synced thread, tap **… → Save for PC**. Choose Review result, Continue or Check delivery. Read-only Antigravity threads also support markers. A marker won’t start work, approve a request or send a draft.

<a href="../../assets/choose-mark-en.png"><img src="../../assets/choose-mark-en.png" width="355" alt="Save for PC shows three choices. This offline example only lasts for the demo."></a>

**On your PC** — Open **Overview → From your phone**. Use Ctrl + F to search by project, device or title. For duplicate names, use Copy thread ID to check the match. Open the thread in its original agent. Click **Remove** when done. The project and conversation stay in place.

<a href="../../assets/bookmark-en.png"><img src="../../assets/bookmark-en.png" width="689" alt="Click View on the Windows overview row for bookmarks."></a>

A pairing can hold 12 markers. Each expires after 12 hours. Minimizing to the tray keeps them. Stopping the connection or exiting Filo on Windows clears them. Sharing and permission changes can also clear affected markers. Save important reminders separately.

## Choose permissions on Windows

Open **Paired devices → Access**. New pairings start with no agents selected. Filo preselects **Allow replies** and **Allow approvals** where available after you choose a source. Other actions are opt-in. For read-only access, clear both and check that all other actions are off.

| Action | Codex | Google Antigravity |
| --- | --- | --- |
| History | Selected threads, selected projects or everything shareable. A project matches an exact folder, excluding subfolders | Select threads on the PC first. Project scope records the selected threads at that time. Add new ones explicitly |
| Follow up | Turn on **Allow replies**. If a message stays queued, check the thread on your PC | Text only. Requires the online component and both global and device permission |
| Review | With **Allow approvals**, review eligible command and file requests that Filo is handling on your PC | Review on the PC |
| Images, files and Git | Separate upload, download and Git permissions. Git needs a scope broader than individual conversations. Image previews support eligible PNG, JPEG and WebP files | Read text here. Handle files on the PC |
| Models | Turn on **Choose model** to see models and reasoning options available on your PC. The desktop app controls queued turns | Choose a tier when supported and permitted. Antigravity assigns the model |
| Usage | Turn on **View usage**. When the account is known, Filo can show limits, reset times and credits | Reliable usage data is unavailable. Unknown does not mean zero |

## Review a Codex request

Open the request above the composer. Review the folder, command or proposed file changes and the effect of the decision before confirming. Declining one request and interrupting the turn have different effects. If something changes or the connection drops, check on the PC. The plan prompt in the demo is illustrative.

<a href="../../assets/approval-en.png"><img src="../../assets/approval-en.png" width="390" alt="A sample Codex prompt to allow a single copy or decline it."></a>

## Allow text follow-ups in Antigravity

1. Keep Antigravity running and signed in under the same Windows user. In Filo, select Agents → Install connector. Read and confirm.
2. In Antigravity, open **Automations** and enable the entry starting with **Pocket**. Refresh Filo and check the component is ready.
3. Under **Agents**, click **Choose threads** or **Manage threads**. Pick the threads and use **Selected only** to check the list. Turn on **Allow replies** and confirm. This applies to every selected thread. You also need to grant access to the phone in **Paired devices → Access**.

If you just want to read, choose **Share read-only**. You can skip the connector. Filo lists up to 120 recent Antigravity threads where you’ve sent a message. You can share up to 60 globally.

## Start a new conversation

Tap **+ New chat** under **All** to pick an agent. From one agent’s tab, that agent is already selected. Verify the source and folder. Choosing a project or drafting text creates nothing on the PC.

<a href="../../assets/draft-new-en.png"><img src="../../assets/draft-new-en.png" width="384" alt="Check the film project and model choice before tapping Send and create."></a>

- **Codex** needs access to **Projects** or **All shared**, plus **More access → New chat**. If the last project is unavailable, choose another. Check the full path for folders with the same name.
- **Antigravity** can only create threads in the Pocket connector’s own project. Keep a compatible connector online and enable replies for the shared threads. On this phone’s access screen, you also need **All shared**, **Allow replies** and **Create in connector project**. Only the creating device sees the new thread during this session. Select it again on the PC after a restart or a change to sharing. To keep access narrow, start the thread on the PC and share just that one.

For a conversation outside a project, start on the PC. When starting a project thread on Android, tap **Send and create** once. If the receipt is uncertain, check recent threads and the original project before trying again.

## Check models, limits and changes

… → Model for this turn appears when supported. `/model`, `/status` and `/diff` open the available model picker, usage and Codex Git changes. They are UI shortcuts and do not run in a terminal. A model label may reflect saved settings. Check actual usage with your provider.

On Windows, go to Paired devices → Access → More access → View usage. Select Codex on Android and tap the balance. The bars show the **remaining** quota for the five-hour and weekly windows. Credits appear separately. The figures below are examples.

<a href="../../assets/usage-en.png"><img src="../../assets/usage-en.png" width="384" alt="Sample five-hour and weekly limits, with a separate credit balance."></a>

The All tab shows a warning when 20% or less remains in a period. If the account or the data cannot be verified, usage is unknown. Check Antigravity on the PC.

[Data and permissions](privacy.md) · [Troubleshooting](help.md)
