<p align="center">
  <a href="https://weirshaw.github.io/Filo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/filo-zh-dark.png">
      <img width="100%" src="assets/filo-zh.png" alt="Filo · 离开电脑，也能接着聊。手机上的 Codex 对话。">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://weirshaw.github.io/Filo/">官网</a> &nbsp; · &nbsp; <a href="docs/zh-CN/start.md">配对指南</a> &nbsp; · &nbsp; <a href="docs/zh-CN/demo.md">离线示例</a> &nbsp; · &nbsp; <a href="README.en.md">English</a>
</p>

**在电脑上用 Codex 或 Google Antigravity，出门后用 Filo 在安卓手机上接着聊。**

出门前，你让 Codex 跑了一轮测试。路上打开 Filo，发现有两项没过。直接回一句「先修这两项」就行，报错信息还在原对话里。

## 快速上手

在 Windows 上登录 Codex 或 Google Antigravity。给电脑和安卓手机[装好 Filo](docs/zh-CN/download.md)，让它们连上同一个可信网络。

1. **电脑上打开 Filo。** 双击 `Pocket.exe`，点「同一网络 → 连接手机」。
2. **核对权限，生成二维码。** 两边都默认选中「全部可共享」，已有和新开的对话都会出现。「允许续聊」和「允许审批」也已勾选。
3. **手机扫码，打开原对话。** 点「扫码连接」，核对两边的 8 位指纹，完全一致再确认。用 Antigravity 发消息前，在电脑上[启用「Pocket 连接」](docs/zh-CN/agents.md#开启-antigravity-文字续聊)。

每次审批都由你决定。只想给这台设备看几条对话？在电脑上打开「配对设备 → 权限」就能改，不用重新扫码。

[查看配对图解](docs/zh-CN/start.md) · [手边只有手机？试试离线示例](docs/zh-CN/demo.md)

## 手机上能做什么？

对话再长，也不用从头翻。点右上角的文件夹，在「问答速览」里找之前的问题，或从「成果」跳到附带文件的那条回复。命令和工具记录默认收起，想看时再展开。

| 操作 | Codex | Google Antigravity |
| --- | --- | --- |
| 继续原对话 | 默认开启 | 文字续聊默认开启，需「Pocket 连接」在线 |
| 审批请求 | 逐条处理 Filo 收到的命令和文件修改请求 | 在 Antigravity 里处理，当前组件无法回传审批决定 |
| 查看成果 | 授权下载后可预览部分图片或保存文件。查看 Git 变更需共享项目并授权 | 手机看文字回复，电脑看文件 |
| 新建对话 | 获得新建权限后，可在授权的项目里新建 | 需单独授权，仅限「Pocket 连接」的专属项目 |

[查看完整功能和权限](docs/zh-CN/agents.md) · [了解数据如何传输和保存](docs/zh-CN/privacy.md)

## 出门前

手机和电脑在同一网络时可以直连。出门后想用流量或其他 Wi-Fi，记得提前通过 Tailscale 单独配对一次。让电脑保持唤醒、联网，把 Filo 最小化到托盘就行。下次在手机上打开 Filo，它会尝试自动重连。

[设置远程连接](docs/zh-CN/remote.md) · [排查连接问题](docs/zh-CN/help.md)
