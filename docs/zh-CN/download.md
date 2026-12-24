[Filo 首页](../../README.md) · [English](../en/download.md) · [第一次连接](start.md)

# 选择文件、核验与更新

**2.0.0-rc.25 为本地预览版，尚未开放公开下载。** 以下说明供已获授权的测试者使用。公开版将通过本项目的 GitHub Releases 提供。若仓库里没有相应发布记录，请等待。

## 每台设备拿哪个文件

| 设备 | 候选文件名 | 打开方式 |
| --- | --- | --- |
| Android 11 或更高，ARM64，有可用的系统 WebView | `Filo-2.0.0-rc.25-Android.apk` | 安卓系统安装器，认准 [Filo 图标](../../assets/filo.png) |
| Windows 10 或 11，x64，.NET Framework 4.8 | `Filo-2.0.0-rc.25-Windows-x64.zip` | 完整解压，运行 `Pocket.exe`，保留 `runtime` |
| 核验用 | `SHA256SUMS.txt` | 与前两份文件放在同一个目录 |

只试「离线示例」需要安卓包。连接真实项目需要手机和电脑两端。电脑上还需已登录的兼容 Codex 或 Google Antigravity 桌面应用，至少一种即可。请使用自己有权操作的设备和项目。

在 GitHub 浏览版本时，看目标版本的 **Assets**。自动出现的 **Source code (zip)** 和 **Source code (tar.gz)** 是文档仓库快照。它们不包含安装程序。当前仅准备 Android ARM64 和 Windows x64 版本。

## 安装前先核验

电脑上把两份安装文件和校验表放在同一目录，在该目录打开 PowerShell。以下命令只读取文件。

```powershell
Get-FileHash -Algorithm SHA256 .\Filo-2.0.0-rc.25-Android.apk, .\Filo-2.0.0-rc.25-Windows-x64.zip | Format-List Path, Hash
Get-Content -LiteralPath .\SHA256SUMS.txt
```

逐文件比较完整的 64 位值，忽略大小写。若不同、来源不明或系统提示风险，请暂停安装。**Windows 程序未做 Authenticode 发布者签名。** 文件校验能发现内容变化，不能独自证明发布者身份。请保留系统防护。

只适用于下列同名候选文件。同一版本重新打包后，校验值可能变化。

**Filo-2.0.0-rc.25-Android.apk** · 20.35 MiB

```text
1c80d1cf526006b3c00eb556ca6e05cd36d05721ce6af4d93c30d9dc623d2f29
```

**Filo-2.0.0-rc.25-Windows-x64.zip** · 5.28 MiB

```text
75ca111e51f36bfb022c27687778f2b7877b5cdb537690bee9f918f73a260c19
```

Android 包名为 `dev.codexpocket.mobile`。熟悉 Android SDK 的用户可用 `apksigner verify --print-certs Filo-2.0.0-rc.25-Android.apk` 核对签名证书 SHA-256。证书摘要与安装文件的摘要不同。

```text
6e1cbd9d790ba16b156bc12aa1b6b48ffa690a9e80dc17f4a26a577d29c5069a
```

## 第一次安装

1. **安卓**　在手机本地打开已核验的 APK，按系统提示完成安装。打开 Filo 后右上角能看到「离线示例」。[先用示例试一次](demo.md)
2. **Windows**　右键 ZIP，选择「全部解压」，放进独立空目录。打开解压后的文件夹，确认 `Pocket.exe` 和 `runtime` 在一起。双击 `Pocket.exe`，从「连接总览」开始。
3. **两端都准备好了**　选[先连一条原对话](start.md)或[设置远程连接](remote.md)。首轮先给只读权限，确认后再决定能不能续聊。

## RC25 与已有用户

本版将安卓和 Windows 的 Filo 标识统一为黑底白线。Windows 启动文件仍叫 `Pocket.exe`，Antigravity 自动化组件仍叫「Pocket 连接」。应用显示名或图标发生变化，不需要为此清除旧数据。

1. 等正在发送、新建或审批的操作有确定结果，另存重要草稿。记下授权范围和临时标记。更新前关闭已开启的 Windows 自动连接，并在 Antigravity 的 Automations 关闭已启用的「Pocket 连接」。
2. 从托盘退出 Windows 旧版。备份旧程序目录，完整解压到空目录，用原 Windows 用户打开新版，避免多版本同时运行。若组件位置改变，选「智能体 → 更新组件位置」，需要续聊再手动启用组件。
3. 复核共享和每台设备的权限，恢复连接。在手机上直接覆盖更新原 Pocket 2 或 Filo 2.x。不要先卸载。若签名不一致，请停止。旧 Pocket 1.x 使用不同身份。
4. 回到「我的电脑」核对有效配对。临时共享、自动唤起、Windows 自动连接和手机保持连接等按需重新确认。旧版程序请勿搭配过期的授权备份或强制降级手机。

Windows ZIP 内有中文使用说明、数据和权限、预览版使用条款、反馈与安全及 `THIRD-PARTY-NOTICES.txt`。请遵守预览包内的使用范围，勿转发内测文件。各组件仍适用对应许可。

[从一条原对话开始](start.md) · [排查问题](help.md) · [数据与权限](privacy.md)
