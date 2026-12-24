[Filo home](../../README.en.md) · [Chinese](../zh-CN/download.md) · [Pair your PC](start.md)

# Install or update Filo

To try Filo on its own, open the [offline demo](demo.md) on Android. To continue your own conversations, set up the Windows app as well.

## What you need

- **Phone** — Android 11 or later on ARM64 with a working system WebView.
- **PC** — Windows 10 or 11 on x64 with .NET Framework 4.8. Sign in to Codex or Google Antigravity under your usual Windows account. Either one is enough.

The apps use Chinese. The illustrations in this guide use English labels.

## Verify the files

Use the APK on Android and the ZIP on Windows. Put the files you received and their matching `SHA256SUMS.txt` in an empty folder. Open PowerShell in that folder.

```powershell
Get-ChildItem -File -Path *.apk, *.zip | Get-FileHash -Algorithm SHA256 | Format-List Path, Hash
Get-Content -LiteralPath .\SHA256SUMS.txt
```

Match each filename and its full 64-character hash. Letter case does not matter. A checksum helps you spot file changes. The Windows app has no publisher signature. If the source is unclear, the hashes differ or your system flags a risk, stop and leave security protections in place.

## First installation

1. **Android** — Open the verified APK on the phone and follow Android’s instructions. Launch Filo and stay on **Connect your PC**.
2. **Windows** — Right-click the ZIP and choose **Extract All**. Use a new folder. Keep `Pocket.exe` and `runtime` together. Double-click `Pocket.exe` to open Filo.
3. **Pair** — On Windows, click **Connect phone**. All shared Codex and Antigravity conversations, replies and individual approvals are selected by default. Review access, generate the QR code and scan it with Filo on your phone.

[Pair on the same network](start.md) · [Connect across networks](remote.md)

## Keep your pairings and drafts

1. Check that any sends, new threads or approval requests have a clear outcome. Save important drafts and markers. If enabled, turn off automatic connection on Windows and the Pocket connector in Antigravity.
2. Quit the old app from the system tray and back up its folder. Extract the new copy into a separate empty folder. Open it as the same Windows user. Run only one copy at a time.
3. If you moved the connector, choose **Agents → Update component location**. Check the shared threads and each device’s permissions before restoring the connection or enabling the connector.
4. On Android, update Pocket 2 or Filo 2.x in place. Keep the app installed. If Android reports a signing mismatch, stop. Pocket 1.x uses a different app identity.
5. Check your pairings under **My computers**. Review sharing and reply settings, automatic wake-up, connection at sign-in and Keep connected on Android. Avoid restoring outdated access records or forcing a downgrade.

[Troubleshooting](help.md) · [Device permissions](privacy.md)
