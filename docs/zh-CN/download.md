[Filo 首页](../../README.md) · [English](../en/download.md) · [第一次连接](start.md)

# 安装与更新

只想看看手机上的效果？打开安卓版 Filo，进入[离线示例](demo.md)就能试。要继续自己的对话，再设置 Windows 端。

## 设备要求

- **手机**　Android 11 及以上，ARM64，系统 WebView 可用。
- **电脑**　Windows 10 或 11，x64，.NET Framework 4.8。用平时的 Windows 账号登录 Codex 或 Google Antigravity，任选其一即可。

## 安装前核对文件

安卓使用 APK，Windows 使用 ZIP。把拿到的文件和对应的 `SHA256SUMS.txt` 放在同一个空文件夹中，在这里打开 PowerShell。

```powershell
Get-ChildItem -File -Path *.apk, *.zip | Get-FileHash -Algorithm SHA256 | Format-List Path, Hash
Get-Content -LiteralPath .\SHA256SUMS.txt
```

按文件名逐个比较完整的 64 位校验值，字母大小写不影响结果。校验值能帮助发现文件变化。Windows 程序没有发布者数字签名。如果来源不明、校验值不一致或系统提示风险，请停止安装，保留系统防护。

## 第一次安装

1. **安卓**　在手机上打开已核验的 APK，按系统提示安装。打开 Filo，停在「连接你的电脑」。
2. **Windows**　右键 ZIP，选择「全部解压」，放到独立的空目录。确认 `Pocket.exe` 与 `runtime` 在一起，双击 `Pocket.exe`，窗口标题是 Filo。
3. **连接**　在 Windows 上点「连接手机」。默认共享 Codex 和 Antigravity 的全部可用对话，同时允许续聊和逐项审批。核对权限后生成二维码，用手机扫码连接。

[同一网络下扫码](start.md) · [使用不同网络](remote.md)

## 保留配对和草稿

1. 等发送、新建和审批有了明确结果，再备份重要草稿和临时标记。如果开启了 Windows 自动连接或 Antigravity 的「Pocket 连接」，先关闭相应开关。
2. 从托盘退出旧版 Filo，备份原程序目录。把新版完整解压到另一个空目录，用原 Windows 用户打开。一次只运行一个版本。
3. 组件路径变了，在「智能体」里点「更新组件位置」。核对每台设备的权限和共享范围，再按需恢复连接和组件。
4. 安卓直接覆盖更新原有的 Pocket 2 或 Filo 2.x，保留应用数据。若提示签名不同，先停止。旧 Pocket 1.x 使用不同的应用标识。
5. 在「我的电脑」确认原配对。核对两端的共享范围和续聊权限，按需检查自动唤起、Windows 自动连接和手机保持连接。请勿恢复过期的授权备份或强制降级。

[连接排查](help.md) · [管理设备权限](privacy.md)
