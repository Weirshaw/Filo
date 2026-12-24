[Filo home](../../README.en.md) · [Chinese](../zh-CN/download.md) · [First connection](start.md)

# Install or update Filo

**2.0.0-rc.25 is a local preview. Public downloads are not available yet.** This guide is for authorized testers. Public builds will appear in GitHub Releases when available.

## Which file goes where?

| Device | Candidate filename | Open with |
| --- | --- | --- |
| Android 11 or later, ARM64, working system WebView | `Filo-2.0.0-rc.25-Android.apk` | Android package installer. Look for the [Filo icon](../../assets/filo.png) |
| Windows 10 or 11, x64, .NET Framework 4.8 | `Filo-2.0.0-rc.25-Windows-x64.zip` | Extract everything. Launch `Pocket.exe` and keep the `runtime` folder |
| Verification | `SHA256SUMS.txt` | Place beside both files |

You only need the APK for the offline demo. To work with a live project you need both apps and a compatible, signed-in Codex or Google Antigravity desktop installation on Windows. One agent is enough. Only connect devices and projects you are authorized to use.

On GitHub, look under **Assets** for the intended release. GitHub’s automatic **Source code (zip)** and **Source code (tar.gz)** downloads are snapshots of this documentation repository. They contain no installers. The current builds target Android ARM64 and Windows x64.

## Verify before installing

Place the APK, ZIP and checksum file together. Open PowerShell in that folder. These commands only read files.

```powershell
Get-FileHash -Algorithm SHA256 .\Filo-2.0.0-rc.25-Android.apk, .\Filo-2.0.0-rc.25-Windows-x64.zip | Format-List Path, Hash
Get-Content -LiteralPath .\SHA256SUMS.txt
```

Compare all 64 characters for each file, ignoring case. Stop if the hashes differ, the source is uncertain or your system flags a risk. **The Windows programs lack Authenticode publisher signatures.** Matching hashes detect changes, but cannot establish who published the files on their own. Keep system protections enabled.

These checksums apply only to the files named below. A rebuild can change the digest even if the label stays the same.

**Filo-2.0.0-rc.25-Android.apk** · 20.35 MiB

```text
1c80d1cf526006b3c00eb556ca6e05cd36d05721ce6af4d93c30d9dc623d2f29
```

**Filo-2.0.0-rc.25-Windows-x64.zip** · 5.28 MiB

```text
75ca111e51f36bfb022c27687778f2b7877b5cdb537690bee9f918f73a260c19
```

The Android package is `dev.codexpocket.mobile`. Android SDK users can run `apksigner verify --print-certs Filo-2.0.0-rc.25-Android.apk` to check the signing certificate SHA-256 below. The certificate digest differs from the APK file digest.

```text
6e1cbd9d790ba16b156bc12aa1b6b48ffa690a9e80dc17f4a26a577d29c5069a
```

## First installation

1. **Android** — Open the verified APK on the phone and follow Android’s installer. Launch Filo and look for Offline demo at the top right. [Try the demo](demo.md)
2. **Windows** — Right-click the ZIP and choose Extract All. Use an empty folder. Check that `Pocket.exe` and `runtime` are together. Open `Pocket.exe` and look for Overview.
3. **Both ready?** [Pair a single conversation](start.md) or [set up remote access](remote.md). Try read-only access first. You can allow replies later.

## Upgrading from Pocket 2 or Filo

Both apps now use the black Filo icon with a folded white line. The Windows launcher remains `Pocket.exe` and the Antigravity automation still starts with **Pocket**. Keep existing data when updating.

1. Check any pending send, creation or approval. Save important drafts separately. Note current permissions and temporary flags. If enabled, turn off Windows auto-connect and disable the Pocket connector under Automations in Antigravity.
2. Exit the Windows app from the tray. Back up the old program folder. Extract the full ZIP to an empty folder and start it under the same Windows user. Run only one version. If the component moved, choose Agents → Update connector location and enable it again when you need follow-ups.
3. Review sharing and each device’s permissions. Resume the connection. Install over Pocket 2 or Filo 2.x on Android. Do not uninstall first. Stop on a signing mismatch. The original Pocket 1.x has a different app identity.
4. Check valid pairings in My computers. Review temporary sharing, agent wake-up, Windows auto-connect and Android keep-connected settings as needed. Avoid restoring stale permission files or forcing an Android downgrade.

The ZIP includes a Chinese manual, data and permission notes, preview terms, feedback and security guidance, and `THIRD-PARTY-NOTICES.txt`. Follow the preview terms. Do not redistribute private builds. Individual component licenses still apply.

[Connect one thread](start.md) · [Troubleshooting](help.md) · [Privacy](privacy.md)
