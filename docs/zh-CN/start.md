[Filo 首页](../../README.md) · [English](../en/start.md) · [安装与校验](download.md)

# 让手机连上电脑

在电脑上生成配对码，手机扫一次，就能打开原来的对话。Codex 和 Antigravity 默认都共享全部可用对话，无需逐条添加。手边只有手机？先试试[离线示例](demo.md)。

## 准备好两台设备

- **Windows 10 / 11 x64**　按平时的方式登录 Codex 或 Google Antigravity，用其中一个就够了。完整解压 Filo，保留 `runtime` 文件夹。
- **Android 11 及以上**　需要 ARM64 和可用的系统 WebView。打开 Filo，停在「连接你的电脑」。[安装与校验](download.md)
- **网络**　手机和电脑接入同一个可信局域网，电脑保持唤醒。同网无需 Tailscale。要用流量或其他 Wi-Fi，请看[远程连接](remote.md)。

## 1　电脑上点「连接手机」

双击 **`Pocket.exe`** 打开 Filo。在「连接总览」里选 **同一网络**，再点右上角的 **连接手机**。

<a href="../../assets/connect.png"><img src="../../assets/connect.png" width="700" alt="在 Windows 版 Filo 里选择同一网络，然后点连接手机。"></a>

## 2　核对默认权限，生成二维码

Codex 和 Antigravity 都默认选中 **全部可共享**。手机能读到已有对话，以后在电脑上新开的也会自动加入。想关闭某个智能体，取消它前面的勾选即可。电脑上已有的共享限制仍然生效。

<a href="../../assets/defaults.png"><img src="../../assets/defaults.png" width="619" alt="新配对时，Codex 和 Antigravity 都默认共享全部可用对话，续聊和审批已勾选。"></a>

- **允许续聊**　你可以在手机上往原对话里发消息。Antigravity 需要电脑上的[「Pocket 连接」](agents.md#开启-antigravity-文字续聊)在线。只看消息不需要安装组件。
- **允许审批**　每次请求都由你本人决定，Filo 不会自动批准。手机能处理 Filo 收到的部分 Codex 请求。Antigravity 目前还需在原应用里审批。
- **其他权限**　新建、文件传输、查看 Git 变更等默认关闭，需要时再开。

确认这部手机可以访问这些内容，点 **核对权限 → 确认并生成二维码**。如果只想共享一个项目或只允许阅读，可以先[缩小范围](privacy.md)，也能在配对后修改。

二维码只能用一次，最长有效 3 分钟。保持窗口展开，关闭或最小化都会让码失效。只扫自己电脑上的码，别转发给其他人。

## 3　手机扫码，核对指纹

在手机上点 **扫码连接**，按提示允许使用相机，扫电脑上的二维码。如果已经有其他连接，从「… → 设置 → 我的电脑 → 添加电脑」进入。

<a href="../../assets/scanner.png"><img src="../../assets/scanner.png" width="348" alt="Filo 连接页上的扫码连接按钮。"></a>

逐位比对两端的 **8 位身份指纹**，区分大小写。完全相同才点 **确认连接**。有一位不同就取消，检查设备和网络。

## 4　打开原来的对话

手机回到「全部」后，点 Codex 或 Antigravity，打开一条熟悉的对话。项目名、标题和最新回复都能对上，就连好了。

<a href="../../assets/task.png"><img src="../../assets/task.png" width="390" alt="示例对话「准备影展开场短片」和三项待审批请求。"></a>

列表会先显示最近的对话。要找更早的记录，在列表底部点「更早的 Codex 对话」或「更早的 Antigravity 对话」。搜索只查已载入的内容。[找不到对话或连不上](help.md)

## 继续对话，按需调整权限

在输入框里补一句，点一次发送。看到「原对话已收到」，说明消息已送达。若一直排队或回执不明，先在电脑上看原对话，避免重复发送。

如果手机显示「只读」，到电脑的 **配对设备 → 权限** 检查这台手机是否允许续聊。用 Antigravity 时，也要确认[连接组件在线](agents.md#开启-antigravity-文字续聊)。改完后等手机同步，无需重新扫码。之前保存的草稿需要自己点发送。

<a href="../../assets/allow.png"><img src="../../assets/allow.png" width="211" alt="Windows 配对设备列表里的权限和移除按钮。"></a>

平时可以把 Filo 最小化到系统托盘，让电脑保持唤醒和联网。下次打开手机版 Filo，它会尝试恢复连接。

[出门前设置远程连接](remote.md) · [管理设备权限](privacy.md) · [常见问题](help.md)
